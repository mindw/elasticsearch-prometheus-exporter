[![build status](https://github.com/mindw/elasticsearch-prometheus-exporter/workflows/CI/badge.svg?branch=master)](https://github.com/mindw/elasticsearch-prometheus-exporter/actions/workflows/ci.yml)
[![CodeQL](https://github.com/mindw/elasticsearch-prometheus-exporter/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/mindw/elasticsearch-prometheus-exporter/actions/workflows/codeql-analysis.yml)

# Prometheus Exporter Plugin for Elasticsearch

This is a builtin exporter from Elasticsearch to Prometheus.
It collects all relevant metrics and makes them available to Prometheus via the Elasticsearch REST API.

**Currently, the available metrics are:**

- Cluster status
- Nodes status:
    - JVM
    - Indices (global)
    - Transport
    - HTTP
    - Scripts
    - Process
    - Operating System
    - File System
    - Circuit Breaker
- Indices status
- Cluster settings (
  selected [disk allocation settings](https://www.elastic.co/guide/en/elasticsearch/reference/master/disk-allocator.html)
  only)
- Prometheus HotSpot metrics

## Fork diff with upstream

- Use JDK 21 (must match ElasticSearch JVM)
- 100% compatible metrics names with upstream.
- 99% of metrics names synced with official documentation.
- Added support OpenMetrics 1.0 format (info, enum, units etc.)
- Expose units where applicable.
- Expose indexing pressure metrics.
- Expose adaptive selection metrics.
- Expose discovery metrics.
- Expose JVM cgroups metrics.
- Expose Elasticsearch node version.
- Expand FS metrics with per device metrics
- Get all times in milliseconds to avoid losing sub second precision.
- Fixed `threadpool` metrics
- Add prometheus `client_hotspot` metrics.
- Fixed test suite.
- Updated GitHub actions.
- Expose 8.x introduced metrics.

## TODO

- Expose SLM metrics (default false)
- Expose Snapshot metrics (default false)
- Expose Data streams metrics (default false)

## Compatibility matrix

### Version 8.X

| Elasticsearch | Plugin    | Release date |
|---------------|-----------|--------------|
| 8.19.27       | 8.19.27.0 | Dec 25, 2026 |
| 8.19.26       | 8.19.26.0 | Nov 27, 2026 |
| 8.19.25       | 8.19.25.0 | Nov 14, 2026 |
| 8.19.24       | 8.19.24.0 | Nov 06, 2026 |
| 8.19.23       | 8.19.23.0 | Oct 10, 2026 |
| 8.19.22       | 8.19.22.0 | Oct 10, 2026 |
| 8.19.21       | 8.19.21.0 | Sep 02, 2026 |
| 8.19.20       | 8.19.20.0 | Aug 14, 2026 |
| 8.19.19       | 8.19.19.0 | Aug 10, 2026 |
| 8.19.16       | 8.19.16.0 | May 30, 2026 |
| 8.19.14       | 8.19.14.0 | Apr 10, 2026 |
| 8.19.13       | 8.19.13.0 | Mar 31, 2026 |
| 8.19.12       | 8.19.12.0 | Mar 03, 2026 |
| 8.19.11       | 8.19.11.0 | Feb 06, 2026 |
| 8.19.10       | 8.19.10.0 | Jan 16, 2026 |
| 8.19.9        | 8.19.9.0  | Dec 20, 2025 |
| 8.19.8        | 8.19.8.0  | Dec 05, 2025 |
| 8.19.7        | 8.19.7.0  | Nov 15, 2025 |
| 8.19.6        | 8.19.6.0  | Oct 26, 2025 |
| 8.19.5        | 8.19.5.0  | Oct 08, 2025 |
| 8.19.4        | 8.19.4.0  | Sep 19, 2025 |
| 8.19.3        | 8.19.3.0  | Sep 06, 2025 |
| 8.19.2        | 8.19.2.0  | Aug 13, 2025 |
| 8.19.1        | 8.19.1.0  | Aug 13, 2025 |
| 8.19.0        | 8.19.0.0  | Aug 13, 2025 |
| 8.18.4        | 8.18.4.0  | Jul 24, 2025 |
| 8.18.3        | 8.18.3.1  | Jul 05, 2025 |
| 8.18.3        | 8.18.3.0  | Jul 05, 2025 |
| 8.18.2        | 8.18.2.0  | May 31, 2025 |
| 8.18.1        | 8.18.1.0  | May 07, 2025 |
| 8.18.0        | 8.18.0.0  | Apr 17, 2025 |
| 8.17.5        | 8.17.5.0  | Apr 17, 2025 |
| 8.17.4        | 8.17.4.0  | Mar 27, 2025 |
| 8.17.3        | 8.17.3.0  | Mar 07, 2025 |
| 8.17.2        | 8.17.2.0  | Feb 13, 2025 |
| 8.17.1        | 8.17.1.0  | Jan 23, 2025 |
| 8.17.0        | 8.17.0.0  | Dec 14, 2024 |
| 8.16.1        | 8.16.1.0  | Nov 23, 2024 |
| 8.16.0        | 8.16.0.0  | Nov 16, 2024 |
| 8.15.4        | 8.15.4.0  | Nov 16, 2024 |
| 8.15.3        | 8.15.3.0  | Oct 19, 2024 |
| 8.15.2        | 8.15.2.0  | Sep 27, 2024 |
| 8.15.1        | 8.15.1.0  | Sep 07, 2024 |
| 8.15.0        | 8.15.0.0  | Aug 16, 2024 |
| 8.14.3        | 8.14.3.0  | Jul 12, 2024 |
| 8.14.2        | 8.14.2.0  | Jul 05, 2024 |
| 8.14.1        | 8.14.1.0  | Jun 14, 2024 |
| 8.14.0        | 8.14.0.0  | Jun 08, 2024 |
| 8.13.4        | 8.13.4.0  | May 16, 2024 |
| 8.13.3        | 8.13.3.0  | May 06, 2024 |
| 8.13.2        | 8.13.2.0  | Apr 20, 2024 |
| 8.12.2        | 8.12.2.0  | Feb 24, 2024 |
| 8.12.1        | 8.12.1.0  | Feb 10, 2024 |
| 8.12.0        | 8.12.0.0  | Jan 19, 2024 |
| 8.11.4        | 8.11.4.0  | Jan 19, 2024 |
| 8.11.3        | 8.11.3.0  | Dec 14, 2023 |
| 8.11.2        | 8.11.2.0  | Dec 09, 2023 |
| 8.11.1        | 8.11.1.0  | Nov 15, 2023 |
| 8.11.0        | 8.11.0.0  | Nov 09, 2023 |
| 8.10.4        | 8.10.4.0  | Oct 18, 2023 |
| 8.10.3        | 8.10.3.0  | Oct 18, 2023 |
| 8.10.2        | 8.10.2.0  | Sep 23, 2023 |
| 8.9.2         | 8.9.2.0   | Sep 09, 2023 |
| 8.9.1         | 8.9.1.0   | Aug 19, 2023 |
| 8.9.0         | 8.9.0.0   | Jul 26, 2023 |
| 8.8.2         | 8.8.2.0   | Jun 30, 2023 |
| 8.8.1         | 8.8.1.0   | Jun 30, 2023 |
| 8.7.1         | 8.7.1.0   | May 05, 2023 |
| 8.7.0         | 8.7.0.0   | Apr 26, 2023 |
| 8.6.2         | 8.6.2.0   | Feb 17, 2023 |
| 8.6.1         | 8.6.1.0   | Jan 28, 2023 |
| 8.6.0         | 8.6.0.0   | Jan 10, 2023 |
| 8.5.3         | 8.5.3.0   | Dec 09, 2022 |
| 8.5.2         | 8.5.2.0   | Nov 25, 2022 |
| 8.5.1         | 8.5.1.0   | Nov 25, 2022 |
| 8.5.0         | 8.5.0.0   | Nov 19, 2022 |
| 8.4.3         | 8.4.3.1   | Oct 28, 2022 |
| 8.4.3         | 8.4.3.0   | Oct 07, 2022 |
| 8.4.2         | 8.4.2.0   | Sep 23, 2022 |
| 8.4.1         | 8.4.1.0   | Sep 16, 2022 |
| 8.4.0         | 8.4.0.0   | Aug 27, 2022 |
| 8.3.3         | 8.3.3.0   | Jul 30, 2022 |
| 8.3.2         | 8.3.2.0   | Jul 09, 2022 |
| 8.3.1         | 8.3.1.0   | Jul 09, 2022 |
| 8.3.0         | 8.3.0.0   | Jul 09, 2022 |
| 8.2.3         | 8.2.3.0   | Jun 15, 2022 |
| 8.2.2         | 8.2.2.0   | May 28, 2022 |
| 8.2.1         | 8.2.1.0   | May 25, 2022 |
| 8.2.0         | 8.2.0.0   | May 04, 2022 |
| 8.1.3         | 8.1.3.0   | Apr 20, 2022 |
| 8.1.2         | 8.1.2.0   | Mar 31, 2022 |
| 8.1.1         | 8.1.1.0   | Mar 30, 2022 |
| 8.0.1         | 8.0.1.0   | Mar 30, 2022 |
| 8.0.0         | 8.0.0.0   | Mar 30, 2022 |

## Install

```
./bin/elasticsearch-plugin install -b \
  https://github.com/mindw/elasticsearch-prometheus-exporter/releases/download/8.19.27.0/prometheus-exporter-8.19.27.0.zip
```

**Do not forget to restart the node after the installation!**

Note that the plugin needs the following special entitlements:

- files: /proc/self/ read

If you have a lot of indices and think this data is irrelevant, you can disable in the main configuration file:

```
prometheus.indices: false
```

To disable exporting cluster settings use:

```
prometheus.cluster.settings: false
```

These settings can be
also [updated dynamically](https://www.elastic.co/guide/en/elasticsearch/reference/master/cluster-update-settings.html).

## Uninstall

`./bin/elasticsearch-plugin remove prometheus-exporter`

Do not forget to restart the node after installation!

## Usage

Metrics are directly available at:

    http://<your-elasticsearch-host>:9200/_prometheus/metrics

As a sample result, you get:

```
# HELP es_process_mem_total_virtual_bytes Memory used by ES process
# TYPE es_process_mem_total_virtual_bytes gauge
es_process_mem_total_virtual_bytes{cluster="develop",node="develop01",} 3.626733568E9
# HELP es_indices_indexing_is_throttled_bool Is indexing throttling ?
# TYPE es_indices_indexing_is_throttled_bool gauge
es_indices_indexing_is_throttled_bool{cluster="develop",node="develop01",} 0.0
# HELP es_jvm_gc_collection_time_seconds Time spent for GC collections
# TYPE es_jvm_gc_collection_time_seconds counter
es_jvm_gc_collection_time_seconds{cluster="develop",node="develop01",gc="old",} 0.0
es_jvm_gc_collection_time_seconds{cluster="develop",node="develop01",gc="young",} 0.0
# HELP es_indices_requestcache_memory_size_bytes Memory used for request cache
# TYPE es_indices_requestcache_memory_size_bytes gauge
es_indices_requestcache_memory_size_bytes{cluster="develop",node="develop01",} 0.0
# HELP es_indices_search_open_contexts_number Number of search open contexts
# TYPE es_indices_search_open_contexts_number gauge
es_indices_search_open_contexts_number{cluster="develop",node="develop01",} 0.0
# HELP es_jvm_mem_nonheap_used_bytes Memory used apart from heap
# TYPE es_jvm_mem_nonheap_used_bytes gauge
es_jvm_mem_nonheap_used_bytes{cluster="develop",node="develop01",} 5.5302736E7

...
```

### Configure the Prometheus target

On your Prometheus servers, configure a new job as usual.

For example, if you have a cluster of 3 nodes:

```YAML
- job_name: elasticsearch
  scrape_interval: 10s
  metrics_path: "/_prometheus/metrics"
  static_configs:
  - targets:
    - node1:9200
    - node2:9200
    - node3:9200
```

Of course, you could use the service discovery service instead of a static config.

Just keep in mind that `metrics_path` must be `/_prometheus/metrics`, otherwise Prometheus will find no metric.

## Project sources

The Maven project site is available at [GitHub](https://github.com/vvanholl/elasticsearch-prometheus-exporter).

## Testing

Project contains [integration tests](src/yamlRestTest/resources/rest-api-spec) implemented using
[rest layer](https://github.com/elastic/elasticsearch/blob/master/TESTING.asciidoc#testing-the-rest-layer)
framework.

To run everything similar to the GitHub Actions pipeline you can do:

```
docker run -v $(pwd):/home/gradle gradle:8.8.0-jdk21 su gradle -c 'gradle check'
```

NOTE: Please keep version in sync with `.github/workflows/ci.yml`

Complete test suite is run using:

```
gradle clean check
```

To run individual test file use:

```
gradle :integTest \
  -Dtests.class=org.elasticsearch.rest.PrometheusRestHandlerClientYamlTestSuiteIT \
  -Dtests.method="test {yaml=resthandler/20_metrics/Prometheus metrics can be pulled}"
```

## Credits

This plugin mainly uses the [Prometheus JVM Client](https://github.com/prometheus/client_java).

## License

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
