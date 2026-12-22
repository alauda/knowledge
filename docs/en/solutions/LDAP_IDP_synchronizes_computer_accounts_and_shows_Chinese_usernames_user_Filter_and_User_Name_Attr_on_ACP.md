---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.1.3
---

# LDAP IDP synchronizes computer accounts and shows Chinese usernames: user Filter and User Name Attr on ACP

## Issue

After an LDAP or Active Directory identity provider is added under **Users** > **IDP** and its users are synchronized, the synchronized user list has one of these problems:

- It contains far more accounts than the expected number of people, and many of them are host names or computer accounts from the directory.
- The usernames of the synchronized users are shown in Chinese characters, while the directory accounts are expected to appear under their Latin names (for example their mail address).

It can also happen that a candidate user Filter that follows an OpenLDAP example returns or saves `0` entries against an Active Directory directory. Synchronization itself does not report an error in these cases.

## Root Cause

### Cause 1: the user Filter does not exclude computer accounts

The LDAP IDP synchronizes the directory entries that the configured user **Filter** (`spec.config.userSearch.filter`) returns below the user **Base DN** (`spec.config.userSearch.baseDN`). When the Filter selects an object class that computer accounts also have — for example `(&(objectClass=user))` or `(&(objectClass=person))` without an exclusion — Active Directory computer objects match the Filter as well, and every host account is synchronized as a user.

The Filter excludes them by adding `(!(objectClass=computer))`, so that only user objects are returned:

```text
(&(objectClass=user)(!(objectClass=computer))(sAMAccountName=*))
```

A Filter written for another directory layout, such as `(&(objectClass=inetOrgPerson)(uid=*))`, does not match Active Directory user objects, which have no `uid` attribute; the query then returns no entries, and the synchronization has nothing to import.

### Cause 2: User Name Attr is mapped to an attribute whose values are in Chinese

**User Name Attr** (`spec.config.userSearch.nameAttr`) becomes the username of the synchronized ACP user; it is the identity value, not only a display label. When it is mapped to a directory attribute that stores the name in Chinese (for example `displayName`), the synchronized usernames are shown in Chinese.

Mapping **User Name Attr** to `mail` makes each synchronized username the user's mail address, which is written in Latin characters. The **Login Field** (`spec.config.userSearch.username`) is configured separately and stays on the login attribute, for example `sAMAccountName` for Active Directory.

## Resolution

### Cause 1: the user Filter does not exclude computer accounts

1. Read the Filter, Base DN and attribute mappings that the IDP currently uses:

   ```bash
   kubectl -n cpaas-system get connector <idp-name> -o jsonpath='filter={.spec.config.userSearch.filter}{"\n"}baseDN={.spec.config.userSearch.baseDN}{"\n"}nameAttr={.spec.config.userSearch.nameAttr}{"\n"}login={.spec.config.userSearch.username}{"\n"}'
   ```

2. Query the directory with the candidate Filter from a host whose network path is equivalent to the cluster, before saving it in the platform. For Active Directory:

   ```bash
   ldapsearch -LLL -x -H ldap://<ldap-server>:389 -D '<bind-dn>' -W \
     -b '<user-base-dn>' -s sub \
     '(&(objectClass=user)(!(objectClass=computer))(sAMAccountName=*))' dn sAMAccountName
   ```

   Use `ldaps://` when the IDP connects with LDAPS. Compare the number of returned entries with the expected population, and check that no returned value is a host name. An empty result means the Filter does not match the directory objects; for example, `(objectClass=inetOrgPerson)` with `(uid=*)` does not match Active Directory user objects.

3. Update the LDAP IDP under **Users** > **IDP**: set **Search Setting** > **Filter** to the Filter that excludes computer accounts, for example `(&(objectClass=user)(!(objectClass=computer))(sAMAccountName=*))`. Do not put a `<username>` placeholder into the Filter; it is run as written during synchronization and only combined with the **Login Field** at login time. Save the IDP.

4. Run **Actions** > **Sync user** and compare the synchronized user count and the entry list with the expected population.

   > **Warning:** Do not delete the IDP to get rid of already-synchronized accounts. Deleting the Connector removes the synchronized users only when **Clean up IDP users and User Groups** is selected, and it removes all users generated from that Connector, not only the unwanted ones. Back up the Connector YAML first; if the Filter change has to be reverted, set the old Filter back and synchronize again.

### Cause 2: User Name Attr is mapped to an attribute whose values are in Chinese

1. Read the current mapping as in Cause 1 step 1 and confirm that `nameAttr` is an attribute whose values are in Chinese. **User Name Attr** is shown in **Field Mapping** of the LDAP IDP.

2. Check the directory attribute that should become the username. Values of **User Name Attr** must be present on every intended user, unique within the IDP and stable. Map **User Name Attr** to `mail` when the mail address is the Latin name the users should appear under.

   > **Warning:** **User Name Attr** is the identity value of the synchronized user. A synchronized IDP user with the same name as an existing ACP user can overwrite or be reassociated with that user while keeping its existing role assignments. Check the new values for collisions with existing users before saving, and keep **Login Field** on the login attribute (`sAMAccountName` for Active Directory) so that users keep logging in as before. Back up the Connector YAML first; rollback: set **User Name Attr** back to the previous attribute and synchronize again.

   ```bash
   kubectl -n cpaas-system get connector <idp-name> -o yaml > "$HOME/connector-<idp-name>.backup.yaml"
   ```

3. In **Users** > **IDP**, update the LDAP IDP: under **Field Mapping** set **User Name Attr** to `mail`, then save. Run **Actions** > **Sync user** and check the user list: the synchronized users are listed under their mail addresses.

## Diagnostic Steps

1. Read the effective search settings and mappings of the IDP:

   ```bash
   kubectl -n cpaas-system get connector <idp-name> -o jsonpath='filter={.spec.config.userSearch.filter}{"\n"}baseDN={.spec.config.userSearch.baseDN}{"\n"}nameAttr={.spec.config.userSearch.nameAttr}{"\n"}login={.spec.config.userSearch.username}{"\n"}'
   ```

   ```text
   filter does not exclude computer objects, host accounts in the user list            -> Cause 1
   nameAttr is an attribute with Chinese values, usernames shown in Chinese            -> Cause 2
   ```

2. Check the `objectClass` of an entry that looks like a host name:

   ```bash
   ldapsearch -LLL -x -H ldap://<ldap-server>:389 -D '<bind-dn>' -W \
     -b '<user-base-dn>' -s sub '(sAMAccountName=<host-name>)' dn objectClass sAMAccountName
   ```

   An entry whose `objectClass` includes `computer` is a computer account; `(!(objectClass=computer))` in the Filter excludes it.

3. If the current Filter returns no entries from the directory, the Filter and Base DN exclude every user. Count the entries with the same Filter in the external query: `0` entries means the platform has nothing to synchronize, and an overall successful synchronization can still have created no users.

4. A synchronization can report success while entries that lack the **User Name Attr** attribute are skipped. Compare the synchronized count and sample entries with the directory query rather than relying on the overall result.
