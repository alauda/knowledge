---
kind:
   - How To
products:
  - Alauda Container Platform
ProductsVersion:
   - 4.3.x and later
tags:
  - LB
  - Ingress NGINX
  - MonitorDashboard
id: KB260600055
---

# How to Add Dashboards for Ingress NGINX

## Overview

This document describes how to add monitoring dashboards for Ingress NGINX after `ingress-nginx-operator` has been installed in a target cluster.

The procedure creates the following resources:

- `ingress-nginx-controller-dashboard`: the dashboard for Ingress NGINX controller instance metrics.
- `ingress-nginx-request-handling-performance-dashboard`: the dashboard for Ingress traffic and request handling metrics.

Ingress NGINX Operator already generates the metrics Service and `ServiceMonitor` when metrics are enabled in the `IngressNginx` instance. This document only adds the two ACP `MonitorDashboard` resources.

## Environment Information

Applicable Versions: ACP 4.3.x and later

## Prerequisites

Before applying the dashboard manifest, ensure that the following conditions are met:

- Ingress NGINX Operator has been installed in the corresponding cluster.
- At least one `IngressNginx` instance has metrics enabled.
- You can access the cluster with `kubectl` and have permission to create `MonitorDashboard` resources in the `cpaas-system` namespace.
- The platform monitoring stack can scrape the `ServiceMonitor` generated for the `IngressNginx` instance.

## Operational Steps

### Step 1: Create the Ingress NGINX dashboard manifest

Save the following content as `ingress-nginx-dashboards.yaml`:

```yaml
apiVersion: ait.alauda.io/v1alpha2
kind: MonitorDashboard
metadata:
  name: ingress-nginx-controller-dashboard
  namespace: cpaas-system
  labels:
    cpaas.io/dashboard.folder: container-platform
    cpaas.io/dashboard.is.home.dashboard: 'false'
    cpaas.io/dashboard.tag.built-in: 'true'
    cpaas.io/dashboard.tag.applications: 'true'
    cpaas.io/published: 'true'
spec:
  body:
    __inputs:
    - name: DS_PROMETHEUS
      label: Prometheus
      description: ''
      type: datasource
      pluginId: prometheus
      pluginName: Prometheus
    __elements: {}
    __requires:
    - type: grafana
      id: grafana
      name: Grafana
      version: 10.4.3
    - type: panel
      id: heatmap
      name: Heatmap
      version: ''
    - type: datasource
      id: prometheus
      name: Prometheus
      version: 1.0.0
    - type: panel
      id: stat
      name: Stat
      version: ''
    - type: panel
      id: table
      name: Table
      version: ''
    - type: panel
      id: timeseries
      name: Time series
      version: ''
    annotations:
      list:
      - builtIn: 1
        datasource:
          type: datasource
          uid: grafana
        enable: true
        hide: true
        iconColor: rgba(0, 211, 255, 1)
        name: Annotations & Alerts
        type: dashboard
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        enable: true
        expr: sum(changes(nginx_ingress_controller_config_last_reload_successful_timestamp_seconds{instance!="unknown",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[30s]))
          by (controller_class)
        hide: false
        iconColor: rgba(255, 96, 96, 1)
        limit: 100
        name: Config Reloads
        showIn: 0
        step: 30s
        tagKeys: controller_class
        tags: []
        titleFormat: Config Reloaded
        type: tags
    editable: true
    fiscalYearStartMonth: 0
    graphTooltip: 0
    id: null
    links: []
    panels:
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            fixedColor: rgb(31, 120, 193)
            mode: fixed
          mappings:
          - options:
              match: 'null'
              result:
                text: N/A
            type: special
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: ops
        overrides: []
      id: 20
      maxDataPoints: 100
      options:
        colorMode: none
        graphMode: area
        justifyMode: auto
        orientation: horizontal
        reduceOptions:
          calcs:
          - mean
          fields: ''
          values: false
        showPercentChange: false
        textMode: auto
        wideLayout: true
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: round(sum(irate(nginx_ingress_controller_requests{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[2m])),
          0.001)
        format: time_series
        intervalFactor: 1
        refId: A
        step: 4
      title: Controller Request Volume
      type: stat
      gridPos:
        h: 3
        w: 6
        x: 0
        y: 0
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            fixedColor: rgb(31, 120, 193)
            mode: fixed
          mappings:
          - options:
              match: 'null'
              result:
                text: N/A
            type: special
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: none
        overrides: []
      gridPos:
        h: 3
        w: 6
        x: 6
        y: 0
      id: 82
      maxDataPoints: 100
      options:
        colorMode: none
        graphMode: area
        justifyMode: auto
        orientation: horizontal
        reduceOptions:
          calcs:
          - mean
          fields: ''
          values: false
        showPercentChange: false
        textMode: auto
        wideLayout: true
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: sum(avg_over_time(nginx_ingress_controller_nginx_process_connections{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",state="active"}[2m]))
        format: time_series
        instant: false
        intervalFactor: 1
        refId: A
        step: 4
      title: Controller Connections
      type: stat
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            fixedColor: rgb(31, 120, 193)
            mode: fixed
          mappings:
          - options:
              match: 'null'
              result:
                text: N/A
            type: special
          thresholds:
            mode: absolute
            steps:
            - color: rgba(245, 54, 54, 0.9)
              value: null
            - color: rgba(237, 129, 40, 0.89)
              value: 95
            - color: rgba(50, 172, 45, 0.97)
              value: 99
          unit: percentunit
        overrides: []
      gridPos:
        h: 3
        w: 6
        x: 12
        y: 0
      id: 21
      maxDataPoints: 100
      options:
        colorMode: none
        graphMode: area
        justifyMode: auto
        orientation: horizontal
        reduceOptions:
          calcs:
          - mean
          fields: ''
          values: false
        showPercentChange: false
        textMode: auto
        wideLayout: true
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: sum(rate(nginx_ingress_controller_requests{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",status!~"[4-5].*"}[2m]))
          / sum(rate(nginx_ingress_controller_requests{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[2m]))
        format: time_series
        intervalFactor: 1
        refId: A
        step: 4
      title: Controller Success Rate (non-4|5xx responses)
      type: stat
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            fixedColor: rgb(31, 120, 193)
            mode: fixed
          decimals: 0
          mappings:
          - options:
              match: 'null'
              result:
                text: N/A
            type: special
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: none
        overrides: []
      gridPos:
        h: 3
        w: 3
        x: 18
        y: 0
      id: 81
      maxDataPoints: 100
      options:
        colorMode: none
        graphMode: area
        justifyMode: auto
        orientation: horizontal
        reduceOptions:
          calcs:
          - sum
          fields: ''
          values: false
        showPercentChange: false
        textMode: auto
        wideLayout: true
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: avg(irate(nginx_ingress_controller_success{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[1m]))
          * 60
        format: time_series
        instant: false
        intervalFactor: 1
        refId: A
        step: 4
      title: Config Reloads
      type: stat
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            fixedColor: rgb(31, 120, 193)
            mode: fixed
          decimals: 0
          mappings:
          - options:
              match: 'null'
              result:
                text: N/A
            type: special
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: none
        overrides: []
      gridPos:
        h: 3
        w: 3
        x: 21
        y: 0
      id: 83
      maxDataPoints: 100
      options:
        colorMode: none
        graphMode: area
        justifyMode: auto
        orientation: horizontal
        reduceOptions:
          calcs:
          - mean
          fields: ''
          values: false
        showPercentChange: false
        textMode: auto
        wideLayout: true
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: count(nginx_ingress_controller_config_last_reload_successful{controller_namespace=~"$controller_namespace"}
          == 0)
        format: time_series
        instant: true
        intervalFactor: 1
        refId: A
        step: 4
      title: Last Config Failed
      type: stat
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 10
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 2
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: true
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: Bps
        overrides: []
      gridPos:
        h: 6
        w: 8
        x: 0
        y: 3
      id: 32
      options:
        legend:
          calcs:
          - mean
          - lastNotNull
          displayMode: list
          placement: bottom
          showLegend: false
          width: 200
        tooltip:
          mode: multi
          sort: none
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: sum (irate (nginx_ingress_controller_request_size_sum{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[2m]))
        format: time_series
        instant: false
        interval: 10s
        intervalFactor: 1
        legendFormat: Received
        metric: network
        refId: A
        step: 10
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: sum (irate (nginx_ingress_controller_response_size_sum{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[2m]))
        format: time_series
        hide: false
        interval: 10s
        intervalFactor: 1
        legendFormat: Sent
        metric: network
        refId: B
        step: 10
      title: Network I/O pressure
      type: timeseries
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 0
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 2
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: true
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: bytes
        overrides:
        - matcher:
            id: byName
            options: max - istio-proxy
          properties:
          - id: color
            value:
              fixedColor: '#890f02'
              mode: fixed
        - matcher:
            id: byName
            options: max - master
          properties:
          - id: color
            value:
              fixedColor: '#bf1b00'
              mode: fixed
        - matcher:
            id: byName
            options: max - prometheus
          properties:
          - id: color
            value:
              fixedColor: '#bf1b00'
              mode: fixed
      gridPos:
        h: 6
        w: 8
        x: 8
        y: 3
      id: 77
      options:
        legend:
          calcs:
          - mean
          - lastNotNull
          displayMode: list
          placement: bottom
          showLegend: false
          width: 200
        tooltip:
          mode: multi
          sort: desc
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: 'avg(nginx_ingress_controller_nginx_process_resident_memory_bytes{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}) '
        format: time_series
        instant: false
        interval: 10s
        intervalFactor: 1
        legendFormat: nginx
        metric: container_memory_usage:sort_desc
        refId: A
        step: 10
      title: Average Memory Usage
      type: timeseries
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: cores
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 0
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 2
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: true
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: line+area
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: rgba(0,0,0,0)
              value: null
          unit: short
        overrides: []
      gridPos:
        h: 6
        w: 8
        x: 16
        y: 3
      id: 79
      options:
        legend:
          calcs:
          - mean
          - lastNotNull
          displayMode: list
          placement: bottom
          showLegend: false
        tooltip:
          mode: multi
          sort: desc
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: 'avg (rate (nginx_ingress_controller_nginx_process_cpu_seconds_total{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[2m])) '
        format: time_series
        interval: 10s
        intervalFactor: 1
        legendFormat: nginx
        metric: container_cpu
        refId: A
        step: 10
      title: Average CPU Usage
      type: timeseries
    refresh: 5s
    schemaVersion: 39
    tags:
    - nginx
    templating:
      list:
      - current:
          selected: false
          text: Prometheus
          value: ${DS_PROMETHEUS}
        hide: 2
        includeAll: false
        label: datasource
        multi: false
        name: DS_PROMETHEUS
        options: []
        query: prometheus
        queryValue: ''
        refresh: 1
        regex: ''
        skipUrlSync: false
        type: datasource
      - allValue: .*
        current: {}
        datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        definition: label_values(nginx_ingress_controller_config_hash, controller_namespace)
        hide: 0
        includeAll: false
        label: Controller Namespace
        multi: false
        name: controller_namespace
        options: []
        query:
          query: label_values(nginx_ingress_controller_config_hash, controller_namespace)
          refId: StandardVariableQuery
        refresh: 1
        regex: ''
        skipUrlSync: false
        sort: 1
        tagValuesQuery: ''
        tagsQuery: ''
        type: query
        useTags: false
      - allValue: .*
        current: {}
        datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        definition: label_values(nginx_ingress_controller_config_hash{controller_namespace=~"$controller_namespace"}, controller_class)
        hide: 0
        includeAll: false
        label: Ingress NGINX Instance
        multi: false
        name: controller_class
        options: []
        query:
          query: label_values(nginx_ingress_controller_config_hash{controller_namespace=~"$controller_namespace"}, controller_class)
          refId: StandardVariableQuery
        refresh: 1
        regex: ''
        skipUrlSync: false
        sort: 1
        tagValuesQuery: ''
        tagsQuery: ''
        type: query
        useTags: false
    time:
      from: now-1h
      to: now
    timepicker:
      refresh_intervals:
      - 5s
      - 10s
      - 30s
      - 2m
      - 5m
      - 15m
      - 30m
      - 1h
      - 2h
      - 1d
      time_options:
      - 5m
      - 15m
      - 1h
      - 6h
      - 12h
      - 24h
      - 2d
      - 7d
      - 30d
    timezone: browser
    title: NGINX Ingress Controller Instance
    uid: nginx
    version: 1
    weekStart: ''
---
apiVersion: ait.alauda.io/v1alpha2
kind: MonitorDashboard
metadata:
  name: ingress-nginx-request-handling-performance-dashboard
  namespace: cpaas-system
  labels:
    cpaas.io/dashboard.folder: container-platform
    cpaas.io/dashboard.is.home.dashboard: 'false'
    cpaas.io/dashboard.tag.built-in: 'true'
    cpaas.io/dashboard.tag.applications: 'true'
    cpaas.io/published: 'true'
spec:
  body:
    __inputs:
    - name: DS_PROMETHEUS
      label: Prometheus
      description: ''
      type: datasource
      pluginId: prometheus
      pluginName: Prometheus
    __elements: {}
    __requires:
    - type: grafana
      id: grafana
      name: Grafana
      version: 10.4.3
    - type: datasource
      id: prometheus
      name: Prometheus
      version: 1.0.0
    - type: panel
      id: timeseries
      name: Time series
      version: ''
    annotations:
      list:
      - builtIn: 1
        datasource:
          type: datasource
          uid: grafana
        enable: true
        hide: true
        iconColor: rgba(0, 211, 255, 1)
        name: Annotations & Alerts
        target:
          limit: 100
          matchAny: false
          tags: []
          type: dashboard
        type: dashboard
    description: ''
    editable: true
    fiscalYearStartMonth: 0
    gnetId: 9614
    graphTooltip: 1
    id: null
    links: []
    liveNow: false
    panels:
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 10
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 2
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: true
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: reqps
        overrides:
        - matcher:
            id: byValue
            options:
              op: gte
              reducer: allIsZero
              value: 0
          properties:
          - id: custom.hideFrom
            value:
              legend: true
              tooltip: true
              viz: false
      gridPos:
        h: 7
        w: 12
        x: 0
        y: 0
      id: 86
      options:
        legend:
          calcs:
          - mean
          displayMode: table
          placement: right
          showLegend: true
        tooltip:
          mode: multi
          sort: none
      pluginVersion: 10.4.3
      repeatDirection: h
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: round(sum(irate(nginx_ingress_controller_requests{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",exported_namespace=~"$ingress_namespace",ingress=~"$ingress"}[2m]))
          by (ingress), 0.001)
        format: time_series
        hide: false
        instant: false
        interval: ''
        intervalFactor: 1
        legendFormat: '{{.ingress}}'
        metric: network
        refId: A
        step: 10
      title: Ingress Request Volume
      type: timeseries
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 0
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 2
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: true
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: percentunit
        overrides:
        - matcher:
            id: byName
            options: max - istio-proxy
          properties:
          - id: color
            value:
              fixedColor: '#890f02'
              mode: fixed
        - matcher:
            id: byName
            options: max - master
          properties:
          - id: color
            value:
              fixedColor: '#bf1b00'
              mode: fixed
        - matcher:
            id: byName
            options: max - prometheus
          properties:
          - id: color
            value:
              fixedColor: '#bf1b00'
              mode: fixed
        - matcher:
            id: byValue
            options:
              op: gte
              reducer: allIsNull
              value: 0
          properties:
          - id: custom.hideFrom
            value:
              legend: true
              tooltip: true
              viz: false
      gridPos:
        h: 7
        w: 12
        x: 12
        y: 0
      id: 87
      options:
        legend:
          calcs:
          - mean
          displayMode: table
          placement: right
          showLegend: true
        tooltip:
          mode: multi
          sort: asc
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: sum(rate(nginx_ingress_controller_requests{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",exported_namespace=~"$ingress_namespace",ingress=~"$ingress",status!~"[4-5].*"}[2m]))
          by (ingress) / sum(rate(nginx_ingress_controller_requests{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",exported_namespace=~"$ingress_namespace",ingress=~"$ingress"}[2m]))
          by (ingress)
        format: time_series
        instant: false
        interval: 10s
        intervalFactor: 1
        legendFormat: '{{.ingress}}'
        metric: container_memory_usage:sort_desc
        refId: A
        step: 10
      title: Ingress Success Rate (non-4|5xx responses)
      type: timeseries
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      description: Summary computed over the last 6 hours.
      fieldConfig:
        defaults:
          color:
            mode: thresholds
          custom:
            align: auto
            cellOptions:
              type: auto
            inspect: false
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
        overrides:
        - matcher:
            id: byName
            options: ingress
          properties:
          - id: displayName
            value: Ingress
          - id: unit
            value: short
          - id: decimals
            value: 2
          - id: custom.align
        - matcher:
            id: byName
            options: 'Value #A'
          properties:
          - id: displayName
            value: P50 Latency
          - id: unit
            value: dtdurations
          - id: custom.align
        - matcher:
            id: byName
            options: 'Value #B'
          properties:
          - id: displayName
            value: P90 Latency
          - id: unit
            value: dtdurations
          - id: custom.align
        - matcher:
            id: byName
            options: 'Value #C'
          properties:
          - id: displayName
            value: P99 Latency
          - id: unit
            value: dtdurations
          - id: custom.align
        - matcher:
            id: byName
            options: 'Value #D'
          properties:
          - id: displayName
            value: IN
          - id: unit
            value: Bps
          - id: decimals
            value: 2
          - id: custom.align
          - id: thresholds
            value:
              mode: absolute
              steps:
              - color: rgba(245, 54, 54, 0.9)
                value: null
              - color: rgba(237, 129, 40, 0.89)
        - matcher:
            id: byName
            options: Time
          properties:
          - id: unit
            value: short
          - id: decimals
            value: 2
          - id: custom.align
          - id: custom.hidden
            value: true
        - matcher:
            id: byName
            options: 'Value #E'
          properties:
          - id: displayName
            value: OUT
          - id: unit
            value: Bps
          - id: decimals
            value: 2
          - id: custom.align
      gridPos:
        h: 8
        w: 24
        x: 0
        y: 7
      hideTimeOverride: false
      id: 75
      options:
        cellHeight: sm
        footer:
          countRows: false
          fields: ''
          reducer:
          - sum
          show: false
        showHeader: true
      pluginVersion: 10.4.3
      repeatDirection: h
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: histogram_quantile(0.50, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[6h]))
          by (le, ingress))
        format: table
        hide: false
        instant: true
        intervalFactor: 1
        legendFormat: '{{.ingress}} p50'
        refId: A
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: histogram_quantile(0.90, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[6h]))
          by (le, ingress))
        format: table
        hide: false
        instant: true
        intervalFactor: 1
        legendFormat: '{{.ingress}} p90'
        refId: B
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: histogram_quantile(0.99, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[6h]))
          by (le, ingress))
        format: table
        hide: false
        instant: true
        intervalFactor: 1
        legendFormat: '{{.ingress}} p99'
        refId: C
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: sum(rate(nginx_ingress_controller_request_size_sum{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[6h]))
          by (ingress)
        format: table
        hide: false
        instant: true
        interval: ''
        intervalFactor: 1
        legendFormat: '{{.ingress}} request bytes'
        refId: D
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: sum(rate(nginx_ingress_controller_response_size_sum{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[6h]))
          by (ingress)
        format: table
        instant: true
        intervalFactor: 1
        legendFormat: '{{.ingress}} response bytes'
        refId: E
      title: Ingress Percentile Response Times and Transfer Rates
      transformations:
      - id: merge
        options:
          reducers: []
      type: table
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 0
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 1
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: auto
            spanNulls: false
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: s
        overrides: []
      gridPos:
        h: 7
        w: 12
        x: 0
        y: 15
      hideTimeOverride: false
      id: 103
      options:
        legend:
          calcs: []
          displayMode: list
          placement: bottom
          showLegend: true
        tooltip:
          mode: multi
          sort: none
      pluginVersion: 8.3.4
      repeatDirection: h
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        exemplar: true
        expr: histogram_quantile(0.80, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[2m]))
          by (le))
        format: time_series
        hide: false
        instant: false
        interval: ''
        intervalFactor: 1
        legendFormat: P80
        refId: C
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        exemplar: true
        expr: histogram_quantile(0.90, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[2m]))
          by (le))
        format: time_series
        hide: false
        instant: false
        interval: ''
        intervalFactor: 1
        legendFormat: P90
        refId: D
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        editorMode: code
        exemplar: true
        expr: histogram_quantile(0.99, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[2m]))
          by (le))
        format: time_series
        hide: false
        instant: false
        interval: ''
        intervalFactor: 1
        legendFormat: P99
        refId: E
      title: Ingress Percentile Response Times (Ingress Namespaces)
      type: timeseries
    - cards: {}
      color:
        cardColor: '#b4ff00'
        colorScale: sqrt
        colorScheme: interpolateWarm
        exponent: 0.5
        mode: spectrum
      dataFormat: tsbuckets
      datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      description: ''
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 10
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 1
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: true
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: s
        overrides: []
      gridPos:
        h: 7
        w: 12
        x: 12
        y: 15
      heatmap: {}
      hideZeroBuckets: false
      highlightCards: true
      id: 89
      legend:
        show: true
      options:
        legend:
          calcs: []
          displayMode: list
          placement: bottom
          showLegend: true
        tooltip:
          mode: multi
          sort: none
      pluginVersion: 10.4.3
      reverseYBuckets: false
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        exemplar: true
        expr: sum(increase(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[2m]))
          by (le)
        format: time_series
        interval: ''
        legendFormat: '{{.le}}'
        refId: A
      title: Ingress Request Latency Buckets (Ingress Namespaces)
      tooltip:
        show: true
        showHistogram: true
      type: timeseries
      xAxis:
        show: true
      yAxis:
        format: s
        logBase: 1
        show: true
      yBucketBound: auto
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            mode: thresholds
          custom:
            align: auto
            cellOptions:
              type: auto
            inspect: false
          decimals: 2
          displayName: ''
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: short
        overrides:
        - matcher:
            id: byName
            options: host
          properties:
          - id: displayName
            value: Host
        - matcher:
            id: byName
            options: 'Value #A'
          properties:
          - id: displayName
            value: TTL (days)
          - id: unit
            value: short
          - id: custom.cellOptions
            value:
              type: color-background
          - id: thresholds
            value:
              mode: absolute
              steps:
              - color: rgba(245, 54, 54, 0.9)
                value: null
              - color: rgba(237, 129, 40, 0.89)
                value: 0
              - color: rgba(50, 172, 45, 0.97)
                value: 8
        - matcher:
            id: byName
            options: Time
          properties:
          - id: custom.hidden
            value: true
      gridPos:
        h: 8
        w: 24
        x: 0
        y: 22
      id: 85
      options:
        cellHeight: sm
        footer:
          countRows: false
          enablePagination: false
          fields: ''
          reducer:
          - sum
          show: false
        showHeader: true
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: (avg(nginx_ingress_controller_ssl_expire_time_seconds{namespace=~"$controller_namespace",class=~"$controller_class",exported_namespace=~"$ingress_namespace",host!="_",secret_name!=""})
          by (host) - time()) / 86400
        format: table
        intervalFactor: 1
        legendFormat: '{{.host}}'
        metric: gke_letsencrypt_cert_expiration
        refId: A
        step: 1
        instant: true
      title: Ingress Certificate Expiry
      type: table
      description: Certificate expiry for TLS secrets used by this Ingress NGINX instance. This metric is emitted per host/secret
        and does not include an ingress label.
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      description: Total time for NGINX and upstream servers to process a request and send a response
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 10
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 1
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: false
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          links: []
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: s
        overrides: []
      gridPos:
        h: 8
        w: 12
        x: 0
        y: 30
      id: 91
      options:
        legend:
          calcs: []
          displayMode: list
          placement: bottom
          showLegend: true
        tooltip:
          mode: multi
          sort: desc
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: "histogram_quantile(\n  0.5,\n  sum by (le)(\n    rate(\n      nginx_ingress_controller_request_duration_seconds_bucket{ingress=~\"\
          $ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"\
          $ingress_namespace\"}[5m]\n    )\n  )\n)"
        interval: ''
        legendFormat: '.5'
        refId: D
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: "histogram_quantile(\n  0.95,\n  sum by (le)(\n    rate(\n    nginx_ingress_controller_request_duration_seconds_bucket{ingress=~\"\
          $ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"\
          $ingress_namespace\"}[5m]\n    )\n  )\n)"
        interval: ''
        legendFormat: '.95'
        refId: B
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: "histogram_quantile(\n  0.99,\n  sum by (le)(\n    rate(\n      nginx_ingress_controller_request_duration_seconds_bucket{ingress=~\"\
          $ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"\
          $ingress_namespace\"}[5m]\n    )\n  )\n)"
        interval: ''
        legendFormat: '.99'
        refId: A
      title: Request Latency Percentiles
      type: timeseries
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      description: The time spent on receiving the response from the upstream server
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 10
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 1
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: false
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          links: []
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: s
        overrides: []
      gridPos:
        h: 8
        w: 12
        x: 12
        y: 30
      id: 94
      options:
        legend:
          calcs: []
          displayMode: list
          placement: bottom
          showLegend: true
        tooltip:
          mode: multi
          sort: desc
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: "histogram_quantile(\n  0.5,\n  sum by (le)(\n    rate(\n      nginx_ingress_controller_response_duration_seconds_bucket{ingress=~\"\
          $ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"\
          $ingress_namespace\"}[5m]\n    )\n  )\n)"
        instant: false
        interval: ''
        intervalFactor: 1
        legendFormat: '.5'
        refId: D
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: "histogram_quantile(\n  0.95,\n  sum by (le)(\n    rate(\n    nginx_ingress_controller_response_duration_seconds_bucket{ingress=~\"\
          $ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"\
          $ingress_namespace\"}[5m]\n    )\n  )\n)"
        interval: ''
        legendFormat: '.95'
        refId: B
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: "histogram_quantile(\n  0.99,\n  sum by (le)(\n    rate(\n      nginx_ingress_controller_response_duration_seconds_bucket{ingress=~\"\
          $ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"\
          $ingress_namespace\"}[5m]\n    )\n  )\n)"
        interval: ''
        legendFormat: '.99'
        refId: A
      title: Upstream Response Latency Percentiles
      type: timeseries
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 10
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 1
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: false
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          links: []
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: reqps
        overrides: []
      gridPos:
        h: 8
        w: 12
        x: 0
        y: 38
      id: 93
      options:
        legend:
          calcs: []
          displayMode: table
          placement: right
          showLegend: true
        tooltip:
          mode: multi
          sort: desc
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: "  sum by (ingress, method, host, path)(\n    rate(\n      nginx_ingress_controller_request_duration_seconds_count{ingress=~\"\
          $ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"\
          $ingress_namespace\"}[5m]\n    )\n  )\n"
        interval: ''
        intervalFactor: 1
        legendFormat: '{{.ingress}} {{.method}} {{.host}}{{.path}}'
        refId: A
      title: Request Rate by Method and Path
      type: timeseries
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      description: For each path observed, its median upstream response time
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 10
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 1
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: false
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          links: []
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: s
        overrides: []
      gridPos:
        h: 8
        w: 12
        x: 12
        y: 38
      id: 98
      options:
        legend:
          calcs: []
          displayMode: table
          placement: right
          showLegend: true
        tooltip:
          mode: multi
          sort: desc
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: "histogram_quantile(\n  .5,\n  sum by (le, ingress, method, host, path)(\n    rate(\n      nginx_ingress_controller_response_duration_seconds_bucket{ingress=~\"\
          $ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"\
          $ingress_namespace\"}[5m]\n    )\n  )\n)"
        interval: ''
        intervalFactor: 1
        legendFormat: '{{.ingress}} {{.method}} {{.host}}{{.path}}'
        refId: A
      title: Median Upstream Response Time by Method and Path
      type: timeseries
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      description: Percentage of 4xx and 5xx responses among all responses.
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 10
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 1
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: false
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          links: []
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: percentunit
        overrides: []
      gridPos:
        h: 8
        w: 12
        x: 0
        y: 46
      id: 100
      options:
        legend:
          calcs: []
          displayMode: table
          placement: right
          showLegend: true
        tooltip:
          mode: multi
          sort: desc
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: sum by (ingress, method, host, path) (rate(nginx_ingress_controller_request_duration_seconds_count{ingress=~"$ingress",status=~"[4-5].*",controller_namespace=~"$controller_namespace",controller_class=~"$controller_class",exported_namespace=~"$ingress_namespace"}[5m]))
          / sum by (ingress, method, host, path) (rate(nginx_ingress_controller_request_duration_seconds_count{ingress=~"$ingress",controller_namespace=~"$controller_namespace",controller_class=~"$controller_class",exported_namespace=~"$ingress_namespace"}[5m]))
        interval: ''
        intervalFactor: 1
        legendFormat: '{{.ingress}} {{.method}} {{.host}}{{.path}}'
        refId: A
      title: Response Error Rate by Method and Path
      type: timeseries
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      description: For each path observed, the sum of upstream request time
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 10
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 1
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: false
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          links: []
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: s
        overrides: []
      gridPos:
        h: 8
        w: 12
        x: 12
        y: 46
      id: 102
      options:
        legend:
          calcs: []
          displayMode: table
          placement: right
          showLegend: true
        tooltip:
          mode: multi
          sort: desc
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: sum by (ingress, method, host, path) (rate(nginx_ingress_controller_response_duration_seconds_sum{controller_namespace=~"$controller_namespace",controller_class=~"$controller_class",exported_namespace=~"$ingress_namespace",ingress=~"$ingress"}[5m]))
        interval: ''
        intervalFactor: 1
        legendFormat: '{{.ingress}} {{.method}} {{.host}}{{.path}}'
        refId: A
      title: Upstream Response Time by Method and Path
      type: timeseries
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 10
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 1
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: false
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          links: []
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: reqps
        overrides: []
      gridPos:
        h: 8
        w: 12
        x: 0
        y: 54
      id: 101
      options:
        legend:
          calcs: []
          displayMode: table
          placement: right
          showLegend: true
        tooltip:
          mode: multi
          sort: desc
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: "  sum (\n    rate(\n      nginx_ingress_controller_request_duration_seconds_count{ingress=~\"$ingress\",status=~\"\
          [4-5].*\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"\
          $ingress_namespace\"}[5m]\n    )\n  ) by(ingress, method, host, path, status)\n"
        interval: ''
        intervalFactor: 1
        legendFormat: '{{.ingress}} {{.method}} {{.host}}{{.path}} {{.status}}'
        refId: A
      title: Response Error Rate by Method and Path
      type: timeseries
    - datasource:
        type: prometheus
        uid: ${DS_PROMETHEUS}
      fieldConfig:
        defaults:
          color:
            mode: palette-classic
          custom:
            axisBorderShow: false
            axisCenteredZero: false
            axisColorMode: text
            axisLabel: ''
            axisPlacement: auto
            barAlignment: 0
            drawStyle: line
            fillOpacity: 10
            gradientMode: none
            hideFrom:
              legend: false
              tooltip: false
              viz: false
            insertNulls: false
            lineInterpolation: linear
            lineWidth: 1
            pointSize: 5
            scaleDistribution:
              type: linear
            showPoints: never
            spanNulls: false
            stacking:
              group: A
              mode: none
            thresholdsStyle:
              mode: 'off'
          links: []
          mappings: []
          thresholds:
            mode: absolute
            steps:
            - color: '#299c46'
              value: null
            - color: '#d44a3a'
              value: 80
          unit: decbytes
        overrides: []
      gridPos:
        h: 8
        w: 12
        x: 12
        y: 54
      id: 99
      options:
        legend:
          calcs: []
          displayMode: table
          placement: right
          showLegend: true
        tooltip:
          mode: multi
          sort: desc
      pluginVersion: 10.4.3
      targets:
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: "sum (\n  rate (\n      nginx_ingress_controller_response_size_sum{ingress=~\"$ingress\",controller_namespace=~\"\
          $controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"$ingress_namespace\"}[5m]\n\
          \  )\n)  by (ingress, method, host, path) / sum (\n  rate(\n      nginx_ingress_controller_response_size_count{ingress=~\"\
          $ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"\
          $ingress_namespace\"}[5m]\n  )\n) by (ingress, method, host, path)\n"
        hide: false
        instant: false
        interval: ''
        intervalFactor: 1
        legendFormat: '{{.ingress}} {{.method}} {{.host}}{{.path}}'
        refId: D
      - datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        expr: '    sum (rate(nginx_ingress_controller_response_size_bucket{ingress=~"$ingress",controller_namespace=~"$controller_namespace",controller_class=~"$controller_class",exported_namespace=~"$ingress_namespace"}[5m]))
          by (le)

          '
        hide: true
        legendFormat: '{{.le}}'
        refId: A
      title: Average Response Size by Method and Path
      type: timeseries
    refresh: 30s
    schemaVersion: 39
    tags:
    - nginx
    templating:
      list:
      - current:
          selected: false
          text: Prometheus
          value: ${DS_PROMETHEUS}
        hide: 2
        includeAll: false
        label: datasource
        multi: false
        name: DS_PROMETHEUS
        options: []
        query: prometheus
        refresh: 1
        regex: ''
        skipUrlSync: false
        type: datasource
      - allValue: .*
        current: {}
        datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        definition: label_values(nginx_ingress_controller_config_hash, controller_namespace)
        hide: 0
        includeAll: false
        label: Controller Namespace
        multi: false
        name: controller_namespace
        options: []
        query:
          query: label_values(nginx_ingress_controller_config_hash, controller_namespace)
          refId: StandardVariableQuery
        refresh: 1
        regex: ''
        skipUrlSync: false
        sort: 1
        tagValuesQuery: ''
        tagsQuery: ''
        type: query
        useTags: false
      - allValue: .*
        current: {}
        datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        definition: label_values(nginx_ingress_controller_config_hash{controller_namespace=~"$controller_namespace"}, controller_class)
        hide: 0
        includeAll: false
        label: Ingress NGINX Instance
        multi: false
        name: controller_class
        options: []
        query:
          query: label_values(nginx_ingress_controller_config_hash{controller_namespace=~"$controller_namespace"}, controller_class)
          refId: StandardVariableQuery
        refresh: 1
        regex: ''
        skipUrlSync: false
        sort: 1
        tagValuesQuery: ''
        tagsQuery: ''
        type: query
        useTags: false
      - allValue: .*
        current: {}
        datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        definition: label_values(nginx_ingress_controller_requests{controller_namespace=~"$controller_namespace",controller_class=~"$controller_class"},
          exported_namespace)
        hide: 0
        includeAll: true
        label: Ingress Namespace
        multi: true
        name: ingress_namespace
        options: []
        query:
          query: label_values(nginx_ingress_controller_requests{controller_namespace=~"$controller_namespace",controller_class=~"$controller_class"},
            exported_namespace)
          refId: StandardVariableQuery
        refresh: 1
        regex: ''
        skipUrlSync: false
        sort: 1
        tagValuesQuery: ''
        tagsQuery: ''
        type: query
        useTags: false
      - allValue: .*
        current: {}
        datasource:
          type: prometheus
          uid: ${DS_PROMETHEUS}
        definition: label_values(nginx_ingress_controller_requests{controller_namespace=~"$controller_namespace",controller_class=~"$controller_class",exported_namespace=~"$ingress_namespace"},
          ingress)
        hide: 0
        includeAll: true
        label: Ingress
        multi: true
        name: ingress
        options: []
        query:
          query: label_values(nginx_ingress_controller_requests{controller_namespace=~"$controller_namespace",controller_class=~"$controller_class",exported_namespace=~"$ingress_namespace"},
            ingress)
          refId: StandardVariableQuery
        refresh: 1
        regex: ''
        skipUrlSync: false
        sort: 1
        tagValuesQuery: ''
        tagsQuery: ''
        type: query
        useTags: false
    time:
      from: now-6h
      to: now
    timepicker:
      refresh_intervals:
      - 5s
      - 10s
      - 30s
      - 2m
      - 5m
      - 15m
      - 30m
      - 1h
      - 2h
      - 1d
      time_options:
      - 5m
      - 15m
      - 1h
      - 6h
      - 12h
      - 24h
      - 2d
      - 7d
      - 30d
    timezone: browser
    title: NGINX Ingress Traffic
    uid: 4GFbkOsZk
    version: 1
    weekStart: ''
```

### Step 2: Apply the dashboard manifest

Apply the manifest to the cluster:

```bash
kubectl apply -f ingress-nginx-dashboards.yaml
```

## Deploy Perses dashboards

Perses dashboards are available on ACP 4.4 and later. Install **Alauda Container Platform Dashboard** in the target cluster, and ensure the Perses server and **Alauda Container Platform Dashboard Essentials** (`observe-api`) are running in the `global` cluster. See [Install Perses Dashboard Components](https://docs.alauda.io/container_platform/4.5/observability/monitor/install_monitor.html#install-perses-dashboard-components).

Make sure ACP monitoring is collecting the component metrics in the target cluster, and use a kubeconfig with permission to create `PersesDashboard` resources in `cpaas-system`. The dashboards use the platform's `acp-observe` data source.

When metrics and ServiceMonitor support are enabled for an `IngressNginx` instance, the Ingress NGINX Operator creates the metrics Service and `ServiceMonitor`. Verify that ACP monitoring is scraping that `ServiceMonitor` before you apply the dashboard manifest.

### Step 1: Create the Perses dashboard manifest

Save the following content as `ingress-nginx-perses-dashboards.yaml`.

```yaml
apiVersion: perses.dev/v1alpha2
kind: PersesDashboard
metadata:
  name: ingress-nginx-controller-dashboard
  namespace: cpaas-system
  labels:
    cpaas.io/dashboard.folder: container-platform
    cpaas.io/dashboard.is.home.dashboard: 'false'
    cpaas.io/dashboard.tag.applications: 'true'
    cpaas.io/dashboard.tag.nginx: 'true'
    cpaas.io/published: 'true'
spec:
  config:
    display:
      name: NGINX Ingress Controller Instance
    duration: 1h
    layouts:
    - kind: Grid
      spec:
        items:
        - content:
            $ref: '#/spec/panels/0'
          height: 3
          width: 6
          x: 0
          'y': 0
        - content:
            $ref: '#/spec/panels/1'
          height: 3
          width: 6
          x: 6
          'y': 0
        - content:
            $ref: '#/spec/panels/2'
          height: 3
          width: 6
          x: 12
          'y': 0
        - content:
            $ref: '#/spec/panels/3'
          height: 3
          width: 3
          x: 18
          'y': 0
        - content:
            $ref: '#/spec/panels/4'
          height: 3
          width: 3
          x: 21
          'y': 0
        - content:
            $ref: '#/spec/panels/5'
          height: 6
          width: 8
          x: 0
          'y': 3
        - content:
            $ref: '#/spec/panels/6'
          height: 6
          width: 8
          x: 8
          'y': 3
        - content:
            $ref: '#/spec/panels/7'
          height: 6
          width: 8
          x: 16
          'y': 3
    panels:
      '0':
        kind: Panel
        spec:
          display:
            name: Controller Request Volume
          plugin:
            kind: StatChart
            spec:
              calculation: mean
              colorMode: none
              format:
                unit: ops/sec
              mappings:
              - kind: Misc
                spec:
                  result:
                    value: N/A
                  value: 'null'
              sparkline: {}
              thresholds:
                mode: absolute
                steps:
                - color: '#299c46'
                  value: 0
                - color: '#d44a3a'
                  value: 80
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  query: round(sum(irate(nginx_ingress_controller_requests{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[2m])), 0.001)
      '1':
        kind: Panel
        spec:
          display:
            name: Controller Connections
          plugin:
            kind: StatChart
            spec:
              calculation: mean
              colorMode: none
              format:
                unit: decimal
              mappings:
              - kind: Misc
                spec:
                  result:
                    value: N/A
                  value: 'null'
              sparkline: {}
              thresholds:
                mode: absolute
                steps:
                - color: '#299c46'
                  value: 0
                - color: '#d44a3a'
                  value: 80
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  query: sum(avg_over_time(nginx_ingress_controller_nginx_process_connections{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",state="active"}[2m]))
      '2':
        kind: Panel
        spec:
          display:
            name: Controller Success Rate (non-4|5xx responses)
          plugin:
            kind: StatChart
            spec:
              calculation: mean
              colorMode: none
              format:
                unit: percent-decimal
              mappings:
              - kind: Misc
                spec:
                  result:
                    value: N/A
                  value: 'null'
              sparkline: {}
              thresholds:
                mode: absolute
                steps:
                - color: rgba(245, 54, 54, 0.9)
                  value: 0
                - color: rgba(237, 129, 40, 0.89)
                  value: 95
                - color: rgba(50, 172, 45, 0.97)
                  value: 99
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  query: sum(rate(nginx_ingress_controller_requests{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",status!~"[4-5].*"}[2m])) / sum(rate(nginx_ingress_controller_requests{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[2m]))
      '3':
        kind: Panel
        spec:
          display:
            name: Config Reloads
          plugin:
            kind: StatChart
            spec:
              calculation: sum
              colorMode: none
              format:
                decimalPlaces: 0
                unit: decimal
              mappings:
              - kind: Misc
                spec:
                  result:
                    value: N/A
                  value: 'null'
              sparkline: {}
              thresholds:
                mode: absolute
                steps:
                - color: '#299c46'
                  value: 0
                - color: '#d44a3a'
                  value: 80
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  query: avg(irate(nginx_ingress_controller_success{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[1m])) * 60
      '4':
        kind: Panel
        spec:
          display:
            name: Last Config Failed
          plugin:
            kind: StatChart
            spec:
              calculation: mean
              colorMode: none
              format:
                decimalPlaces: 0
                unit: decimal
              mappings:
              - kind: Misc
                spec:
                  result:
                    value: N/A
                  value: 'null'
              sparkline: {}
              thresholds:
                mode: absolute
                steps:
                - color: '#299c46'
                  value: 0
                - color: '#d44a3a'
                  value: 80
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierInstantQuery
                spec:
                  query: count(nginx_ingress_controller_config_last_reload_successful{controller_namespace=~"$controller_namespace"} == 0)
      '5':
        kind: Panel
        spec:
          display:
            name: Network I/O pressure
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: list
                position: bottom
                values:
                - mean
                - last-number
              visual:
                areaOpacity: 0.1
                connectNulls: true
                display: line
                lineWidth: 2
              yAxis:
                format:
                  unit: bytes/sec
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: Received
                  query: sum (irate (nginx_ingress_controller_request_size_sum{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[2m]))
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: Sent
                  query: sum (irate (nginx_ingress_controller_response_size_sum{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[2m]))
      '6':
        kind: Panel
        spec:
          display:
            name: Average Memory Usage
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: list
                position: bottom
                values:
                - mean
                - last-number
              visual:
                areaOpacity: 0
                connectNulls: true
                display: line
                lineWidth: 2
              yAxis:
                format:
                  unit: bytes
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: nginx
                  query: 'avg(nginx_ingress_controller_nginx_process_resident_memory_bytes{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}) '
      '7':
        kind: Panel
        spec:
          display:
            name: Average CPU Usage
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: list
                position: bottom
                values:
                - mean
                - last-number
              visual:
                areaOpacity: 0
                connectNulls: true
                display: line
                lineWidth: 2
              yAxis:
                format:
                  unit: decimal
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: nginx
                  query: 'avg (rate (nginx_ingress_controller_nginx_process_cpu_seconds_total{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace"}[2m])) '
    variables:
    - kind: ListVariable
      spec:
        allowAllValue: false
        allowMultiple: false
        defaultValue: ${DS_PROMETHEUS}
        display:
          hidden: true
          name: datasource
        name: DS_PROMETHEUS
        plugin:
          kind: StaticListVariable
          spec:
            values:
            - grafana
            - migration
            - not
            - supported
    - kind: ListVariable
      spec:
        allowAllValue: false
        allowMultiple: false
        display:
          hidden: false
          name: Controller Namespace
        name: controller_namespace
        plugin:
          kind: ACPCourierVariable
          spec:
            labelName: controller_namespace
            matchers:
            - nginx_ingress_controller_config_hash
        sort: alphabetical-asc
    - kind: ListVariable
      spec:
        allowAllValue: false
        allowMultiple: false
        display:
          hidden: false
          name: Ingress NGINX Instance
        name: controller_class
        plugin:
          kind: ACPCourierVariable
          spec:
            labelName: controller_class
            matchers:
            - nginx_ingress_controller_config_hash{controller_namespace=~"$controller_namespace"}
        sort: alphabetical-asc
---
apiVersion: perses.dev/v1alpha2
kind: PersesDashboard
metadata:
  name: ingress-nginx-request-handling-performance-dashboard
  namespace: cpaas-system
  labels:
    cpaas.io/dashboard.folder: container-platform
    cpaas.io/dashboard.is.home.dashboard: 'false'
    cpaas.io/dashboard.tag.applications: 'true'
    cpaas.io/dashboard.tag.nginx: 'true'
    cpaas.io/published: 'true'
spec:
  config:
    display:
      name: NGINX Ingress Traffic
    duration: 1h
    layouts:
    - kind: Grid
      spec:
        items:
        - content:
            $ref: '#/spec/panels/0'
          height: 7
          width: 12
          x: 0
          'y': 0
        - content:
            $ref: '#/spec/panels/1'
          height: 7
          width: 12
          x: 12
          'y': 0
        - content:
            $ref: '#/spec/panels/2'
          height: 8
          width: 24
          x: 0
          'y': 7
        - content:
            $ref: '#/spec/panels/3'
          height: 7
          width: 12
          x: 0
          'y': 15
        - content:
            $ref: '#/spec/panels/4'
          height: 7
          width: 12
          x: 12
          'y': 15
        - content:
            $ref: '#/spec/panels/5'
          height: 8
          width: 24
          x: 0
          'y': 22
        - content:
            $ref: '#/spec/panels/6'
          height: 8
          width: 12
          x: 0
          'y': 30
        - content:
            $ref: '#/spec/panels/7'
          height: 8
          width: 12
          x: 12
          'y': 30
        - content:
            $ref: '#/spec/panels/8'
          height: 8
          width: 12
          x: 0
          'y': 38
        - content:
            $ref: '#/spec/panels/9'
          height: 8
          width: 12
          x: 12
          'y': 38
        - content:
            $ref: '#/spec/panels/10'
          height: 8
          width: 12
          x: 0
          'y': 46
        - content:
            $ref: '#/spec/panels/11'
          height: 8
          width: 12
          x: 12
          'y': 46
        - content:
            $ref: '#/spec/panels/12'
          height: 8
          width: 12
          x: 0
          'y': 54
        - content:
            $ref: '#/spec/panels/13'
          height: 8
          width: 12
          x: 12
          'y': 54
    panels:
      '0':
        kind: Panel
        spec:
          display:
            name: Ingress Request Volume
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: table
                position: right
                values:
                - mean
              visual:
                areaOpacity: 0.1
                connectNulls: true
                display: line
                lineWidth: 2
              yAxis:
                format:
                  unit: requests/sec
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '{{ingress}}'
                  query: round(sum(irate(nginx_ingress_controller_requests{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",exported_namespace=~"$ingress_namespace",ingress=~"$ingress"}[2m])) by (ingress), 0.001)
      '1':
        kind: Panel
        spec:
          display:
            name: Ingress Success Rate (non-4|5xx responses)
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: table
                position: right
                values:
                - mean
              visual:
                areaOpacity: 0
                connectNulls: true
                display: line
                lineWidth: 2
              yAxis:
                format:
                  unit: percent-decimal
                max: 1
                min: 0
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '{{ingress}}'
                  query: sum(rate(nginx_ingress_controller_requests{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",exported_namespace=~"$ingress_namespace",ingress=~"$ingress",status!~"[4-5].*"}[2m])) by (ingress) / sum(rate(nginx_ingress_controller_requests{controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",exported_namespace=~"$ingress_namespace",ingress=~"$ingress"}[2m])) by (ingress)
      '10':
        kind: Panel
        spec:
          display:
            description: Percentage of 4xx and 5xx responses among all responses.
            name: Response Error Rate by Method and Path
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: table
                position: right
              visual:
                areaOpacity: 0.1
                connectNulls: false
                display: line
                lineWidth: 1
              yAxis:
                format:
                  unit: percent-decimal
                max: 1
                min: 0
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '{{ingress}} {{method}} {{host}}{{path}}'
                  query: sum by (ingress, method, host, path) (rate(nginx_ingress_controller_request_duration_seconds_count{ingress=~"$ingress",status=~"[4-5].*",controller_namespace=~"$controller_namespace",controller_class=~"$controller_class",exported_namespace=~"$ingress_namespace"}[5m])) / sum by (ingress, method, host, path) (rate(nginx_ingress_controller_request_duration_seconds_count{ingress=~"$ingress",controller_namespace=~"$controller_namespace",controller_class=~"$controller_class",exported_namespace=~"$ingress_namespace"}[5m]))
      '11':
        kind: Panel
        spec:
          display:
            description: For each path observed, the sum of upstream request time
            name: Upstream Response Time by Method and Path
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: table
                position: right
              visual:
                areaOpacity: 0.1
                connectNulls: false
                display: line
                lineWidth: 1
              yAxis:
                format:
                  unit: seconds
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '{{ingress}} {{method}} {{host}}{{path}}'
                  query: sum by (ingress, method, host, path) (rate(nginx_ingress_controller_response_duration_seconds_sum{controller_namespace=~"$controller_namespace",controller_class=~"$controller_class",exported_namespace=~"$ingress_namespace",ingress=~"$ingress"}[5m]))
      '12':
        kind: Panel
        spec:
          display:
            name: Response Error Rate by Method and Path
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: table
                position: right
              visual:
                areaOpacity: 0.1
                connectNulls: false
                display: line
                lineWidth: 1
              yAxis:
                format:
                  unit: requests/sec
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '{{ingress}} {{method}} {{host}}{{path}} {{status}}'
                  query: "  sum (\n    rate(\n      nginx_ingress_controller_request_duration_seconds_count{ingress=~\"$ingress\",status=~\"[4-5].*\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"$ingress_namespace\"}[5m]\n    )\n  ) by(ingress, method, host, path, status)\n"
      '13':
        kind: Panel
        spec:
          display:
            name: Average Response Size by Method and Path
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: table
                position: right
              visual:
                areaOpacity: 0.1
                connectNulls: false
                display: line
                lineWidth: 1
              yAxis:
                format:
                  unit: bytes
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '{{ingress}} {{method}} {{host}}{{path}}'
                  query: "sum (\n  rate (\n      nginx_ingress_controller_response_size_sum{ingress=~\"$ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"$ingress_namespace\"}[5m]\n  )\n)  by (ingress, method, host, path) / sum (\n  rate(\n      nginx_ingress_controller_response_size_count{ingress=~\"$ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"$ingress_namespace\"}[5m]\n  )\n) by (ingress, method, host, path)\n"
      '2':
        kind: Panel
        spec:
          display:
            description: Summary computed over the last 6 hours.
            name: Ingress Percentile Response Times and Transfer Rates
          plugin:
            kind: Table
            spec:
              columnSettings:
              - header: Ingress
                name: ingress
                width: 200
              - format:
                  decimalPlaces: 2
                  unit: seconds
                header: P50 Latency
                name: 'value #1'
                width: 145
              - format:
                  decimalPlaces: 2
                  unit: seconds
                header: P90 Latency
                name: 'value #2'
                width: 145
              - format:
                  decimalPlaces: 2
                  unit: seconds
                header: P99 Latency
                name: 'value #3'
                width: 145
              - format:
                  decimalPlaces: 2
                  unit: bytes/sec
                header: IN
                name: 'value #4'
                width: 145
              - format:
                  decimalPlaces: 2
                  unit: bytes/sec
                header: OUT
                name: 'value #5'
                width: 145
              - hide: true
                name: timestamp
              transforms:
              - kind: MergeSeries
                spec: {}
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierInstantQuery
                spec:
                  legendFormat: '{{ingress}} p50'
                  query: histogram_quantile(0.50, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[6h])) by (le, ingress))
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierInstantQuery
                spec:
                  legendFormat: '{{ingress}} p90'
                  query: histogram_quantile(0.90, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[6h])) by (le, ingress))
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierInstantQuery
                spec:
                  legendFormat: '{{ingress}} p99'
                  query: histogram_quantile(0.99, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[6h])) by (le, ingress))
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierInstantQuery
                spec:
                  legendFormat: '{{ingress}} request bytes'
                  query: sum(rate(nginx_ingress_controller_request_size_sum{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[6h])) by (ingress)
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierInstantQuery
                spec:
                  legendFormat: '{{ingress}} response bytes'
                  query: sum(rate(nginx_ingress_controller_response_size_sum{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[6h])) by (ingress)
      '3':
        kind: Panel
        spec:
          display:
            name: Ingress Percentile Response Times (Ingress Namespaces)
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: list
                position: bottom
              visual:
                areaOpacity: 0
                connectNulls: false
                display: line
                lineWidth: 1
              yAxis:
                format:
                  unit: seconds
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: P80
                  query: histogram_quantile(0.80, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[2m])) by (le))
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: P90
                  query: histogram_quantile(0.90, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[2m])) by (le))
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: P99
                  query: histogram_quantile(0.99, sum(rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[2m])) by (le))
      '4':
        kind: Panel
        spec:
          display:
            description: Cumulative request count per latency bucket over the previous two minutes. Each legend value is the bucket upper bound in seconds; +Inf includes all requests.
            name: Ingress Request Latency Buckets (Ingress Namespaces)
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: list
                position: bottom
              visual:
                areaOpacity: 0.1
                connectNulls: true
                display: line
                lineWidth: 1
              yAxis:
                format:
                  decimalPlaces: 0
                  unit: decimal
                label: Requests per 2 min
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '{{le}}'
                  query: sum(increase(nginx_ingress_controller_request_duration_seconds_bucket{ingress!="",controller_class=~"$controller_class",controller_namespace=~"$controller_namespace",ingress=~"$ingress",exported_namespace=~"$ingress_namespace"}[2m])) by (le)
      '5':
        kind: Panel
        spec:
          display:
            description: Certificate expiry for TLS secrets used by this Ingress NGINX instance. This metric is emitted per host/secret and does not include an ingress label.
            name: Ingress Certificate Expiry
          plugin:
            kind: Table
            spec:
              columnSettings:
              - header: Host
                name: host
                width: 240
              - format:
                  decimalPlaces: 2
                  unit: decimal
                header: TTL (days)
                name: value
                width: 150
              - hide: true
                name: timestamp
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierInstantQuery
                spec:
                  legendFormat: '{{host}}'
                  query: (avg(nginx_ingress_controller_ssl_expire_time_seconds{namespace=~"$controller_namespace",class=~"$controller_class",exported_namespace=~"$ingress_namespace",host!="_",secret_name!=""}) by (host) - time()) / 86400
      '6':
        kind: Panel
        spec:
          display:
            description: Total time for NGINX and upstream servers to process a request and send a response
            name: Request Latency Percentiles
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: list
                position: bottom
              visual:
                areaOpacity: 0.1
                connectNulls: false
                display: line
                lineWidth: 1
              yAxis:
                format:
                  unit: seconds
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '.5'
                  query: "histogram_quantile(\n  0.5,\n  sum by (le)(\n    rate(\n      nginx_ingress_controller_request_duration_seconds_bucket{ingress=~\"$ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"$ingress_namespace\"}[5m]\n    )\n  )\n)"
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '.95'
                  query: "histogram_quantile(\n  0.95,\n  sum by (le)(\n    rate(\n    nginx_ingress_controller_request_duration_seconds_bucket{ingress=~\"$ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"$ingress_namespace\"}[5m]\n    )\n  )\n)"
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '.99'
                  query: "histogram_quantile(\n  0.99,\n  sum by (le)(\n    rate(\n      nginx_ingress_controller_request_duration_seconds_bucket{ingress=~\"$ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"$ingress_namespace\"}[5m]\n    )\n  )\n)"
      '7':
        kind: Panel
        spec:
          display:
            description: The time spent on receiving the response from the upstream server
            name: Upstream Response Latency Percentiles
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: list
                position: bottom
              visual:
                areaOpacity: 0.1
                connectNulls: false
                display: line
                lineWidth: 1
              yAxis:
                format:
                  unit: seconds
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '.5'
                  query: "histogram_quantile(\n  0.5,\n  sum by (le)(\n    rate(\n      nginx_ingress_controller_response_duration_seconds_bucket{ingress=~\"$ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"$ingress_namespace\"}[5m]\n    )\n  )\n)"
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '.95'
                  query: "histogram_quantile(\n  0.95,\n  sum by (le)(\n    rate(\n    nginx_ingress_controller_response_duration_seconds_bucket{ingress=~\"$ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"$ingress_namespace\"}[5m]\n    )\n  )\n)"
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '.99'
                  query: "histogram_quantile(\n  0.99,\n  sum by (le)(\n    rate(\n      nginx_ingress_controller_response_duration_seconds_bucket{ingress=~\"$ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"$ingress_namespace\"}[5m]\n    )\n  )\n)"
      '8':
        kind: Panel
        spec:
          display:
            name: Request Rate by Method and Path
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: table
                position: right
              visual:
                areaOpacity: 0.1
                connectNulls: false
                display: line
                lineWidth: 1
              yAxis:
                format:
                  unit: requests/sec
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '{{ingress}} {{method}} {{host}}{{path}}'
                  query: "  sum by (ingress, method, host, path)(\n    rate(\n      nginx_ingress_controller_request_duration_seconds_count{ingress=~\"$ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"$ingress_namespace\"}[5m]\n    )\n  )\n"
      '9':
        kind: Panel
        spec:
          display:
            description: For each path observed, its median upstream response time
            name: Median Upstream Response Time by Method and Path
          plugin:
            kind: TimeSeriesChart
            spec:
              legend:
                mode: table
                position: right
              visual:
                areaOpacity: 0.1
                connectNulls: false
                display: line
                lineWidth: 1
              yAxis:
                format:
                  unit: seconds
          queries:
          - kind: TimeSeriesQuery
            spec:
              plugin:
                kind: ACPCourierQuery
                spec:
                  legendFormat: '{{ingress}} {{method}} {{host}}{{path}}'
                  query: "histogram_quantile(\n  .5,\n  sum by (le, ingress, method, host, path)(\n    rate(\n      nginx_ingress_controller_response_duration_seconds_bucket{ingress=~\"$ingress\",controller_namespace=~\"$controller_namespace\",controller_class=~\"$controller_class\",exported_namespace=~\"$ingress_namespace\"}[5m]\n    )\n  )\n)"
    variables:
    - kind: ListVariable
      spec:
        allowAllValue: false
        allowMultiple: false
        defaultValue: ${DS_PROMETHEUS}
        display:
          hidden: true
          name: datasource
        name: DS_PROMETHEUS
        plugin:
          kind: StaticListVariable
          spec:
            values:
            - grafana
            - migration
            - not
            - supported
    - kind: ListVariable
      spec:
        allowAllValue: false
        allowMultiple: false
        display:
          hidden: false
          name: Controller Namespace
        name: controller_namespace
        plugin:
          kind: ACPCourierVariable
          spec:
            labelName: controller_namespace
            matchers:
            - nginx_ingress_controller_config_hash
        sort: alphabetical-asc
    - kind: ListVariable
      spec:
        allowAllValue: false
        allowMultiple: false
        display:
          hidden: false
          name: Ingress NGINX Instance
        name: controller_class
        plugin:
          kind: ACPCourierVariable
          spec:
            labelName: controller_class
            matchers:
            - nginx_ingress_controller_config_hash{controller_namespace=~"$controller_namespace"}
        sort: alphabetical-asc
    - kind: ListVariable
      spec:
        allowAllValue: true
        allowMultiple: true
        customAllValue: .*
        display:
          hidden: false
          name: Ingress Namespace
        name: ingress_namespace
        plugin:
          kind: ACPCourierVariable
          spec:
            labelName: exported_namespace
            matchers:
            - nginx_ingress_controller_requests{controller_namespace=~"$controller_namespace",controller_class=~"$controller_class"}
        sort: alphabetical-asc
    - kind: ListVariable
      spec:
        allowAllValue: true
        allowMultiple: true
        customAllValue: .*
        display:
          hidden: false
          name: Ingress
        name: ingress
        plugin:
          kind: ACPCourierVariable
          spec:
            labelName: ingress
            matchers:
            - nginx_ingress_controller_requests{controller_namespace=~"$controller_namespace",controller_class=~"$controller_class",exported_namespace=~"$ingress_namespace"}
        sort: alphabetical-asc
```

### Step 2: Apply the Perses dashboard manifest

```shell
kubectl apply -f ingress-nginx-perses-dashboards.yaml
```

### Verify the Perses dashboards

```shell
kubectl get persesdashboards.perses.dev -n cpaas-system \
  ingress-nginx-controller-dashboard \
  ingress-nginx-request-handling-performance-dashboard
```

In **Platform Management**, go to **Operations Center** > **Monitor** > **Dashboards (Perses)** and select the target cluster. Open the two dashboards in the `container-platform` folder. In the controller dashboard, select the controller namespace and instance and check request volume and configuration reload metrics. In the traffic dashboard, switch the Ingress namespace and Ingress, and check request volume, success rate, and latency.

To remove the Perses dashboards, run `kubectl delete -f ingress-nginx-perses-dashboards.yaml`.

## Dashboard Details

### NGINX Ingress Controller Instance

This dashboard focuses on the Ingress NGINX controller instance. It uses controller-level variables, including controller namespace and Ingress NGINX controller class.

It contains the following panels:

- `Controller Request Volume`: request rate handled by the selected controller instance.
- `Controller Connections`: active NGINX connections.
- `Controller Success Rate (non-4|5xx responses)`: controller-level success rate.
- `Config Reloads`: controller configuration reload count.
- `Last Config Failed`: whether the latest configuration reload failed.
- `Network I/O pressure`: request and response transfer rate.
- `Average Memory Usage`: NGINX process memory usage.
- `Average CPU Usage`: NGINX process CPU usage.

### NGINX Ingress Traffic

This dashboard focuses on workload Ingress traffic handled by the selected Ingress NGINX instance. It uses controller namespace, controller class, workload Ingress namespace, and workload Ingress variables. The workload Ingress variable supports selecting all Ingress objects in the selected namespace.

It contains the following panels:

- `Ingress Request Volume`: per-Ingress request rate.
- `Ingress Success Rate (non-4|5xx responses)`: per-Ingress success rate.
- `Ingress Percentile Response Times and Transfer Rates`: percentile response time and transfer rate summary.
- `Ingress Certificate Expiry`: TLS certificate expiry by host.
- `Request Handling Performance`: request handling overview.
- `Response Latency Heatmap`: request duration bucket distribution.
- `Request Latency Percentiles`: p50, p95, and p99 request latency.
- `Upstream Response Latency Percentiles`: p50, p95, and p99 upstream response latency.
- `Request Rate by Method and Path`: request rate grouped by Ingress, method, host, and path.
- `Median Upstream Response Time by Method and Path`: median upstream response time grouped by method, host, and path.
- `Response Error Rate by Method and Path`: response error rate grouped by method, host, path, and status.
- `Upstream Response Time by Method and Path`: upstream response time grouped by method, host, and path.
- `Average Response Size by Method and Path`: average response size grouped by method, host, and path.
