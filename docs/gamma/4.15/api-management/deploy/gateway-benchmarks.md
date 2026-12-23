---
description: Release-over-release performance results for the API Management Gateway on sync proxy APIs, with the scenarios and controlled environment used to produce them.
---

# Gateway benchmarks

These results track the performance of the API Management Gateway across releases under a fixed configuration. Each scenario differs only in the plan securing the API, or in the policy applied to it, so that the figures isolate the cost of that one difference.

The scenarios and the environment stay fixed between releases so that results remain directly comparable. Any change to either is recorded here, because a change to the environment invalidates comparison with earlier results.

{% hint style="info" %}
These results are measured in a controlled internal environment and are intended to surface changes between releases. They don't establish the maximum capacity of the Gateway, they aren't a capacity guarantee for your own deployment, and the environment isn't published for independent reproduction.
{% endhint %}

## Test scenarios

<table>
    <thead>
        <tr>
            <th width="320">Scenario</th>
            <th>Configuration</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td>Sync proxy API on a keyless plan, no policies applied</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td>Sync proxy API on an API key plan</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td>Sync proxy API on an OAuth 2.0 plan</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td>Sync proxy API on a keyless plan with a rate limiting policy applied. The policy was configured with Redis as its backing store, so this scenario includes the cost of the Redis round trip.</td>
        </tr>
    </tbody>
</table>

## Test environment

The test uses three separate Kubernetes clusters on Microsoft Azure, so that load generation and backend processing never compete with the Gateway for resources.

<table>
    <thead>
        <tr>
            <th width="260">Setting</th>
            <th>Value</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Load generator cluster</td>
            <td><code>Standard_D8s_v6</code> nodes</td>
        </tr>
        <tr>
            <td>Backend cluster</td>
            <td><code>Standard_D8s_v6</code> nodes</td>
        </tr>
        <tr>
            <td>Gateway cluster (system under test)</td>
            <td>Compute-optimized <code>Standard_F8as_v6</code> nodes</td>
        </tr>
        <tr>
            <td>Gateway CPU</td>
            <td>4 vCPU, set as both request and limit</td>
        </tr>
        <tr>
            <td>Gateway memory</td>
            <td>3 GiB</td>
        </tr>
        <tr>
            <td>JVM heap</td>
            <td>75% of allocated memory</td>
        </tr>
    </tbody>
</table>

No tuning was applied beyond the Gateway configuration above.

## Test method

Load is generated from the load generator cluster and sent to the Gateway, which forwards each request to the backend cluster.

<table>
    <thead>
        <tr>
            <th width="260">Setting</th>
            <th>Value</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Load generation tool</td>
            <td>k6</td>
        </tr>
        <tr>
            <td>Monitoring</td>
            <td>Grafana</td>
        </tr>
        <tr>
            <td>Protocol</td>
            <td>HTTPS</td>
        </tr>
        <tr>
            <td>Duration</td>
            <td>15 minutes per scenario</td>
        </tr>
        <tr>
            <td>Runs</td>
            <td>One run per scenario, per release</td>
        </tr>
        <tr>
            <td>Measurement window</td>
            <td>The steady-state portion of the run, excluding ramp-up</td>
        </tr>
        <tr>
            <td>Request payload size</td>
            <td>1 KB</td>
        </tr>
        <tr>
            <td>Backend latency</td>
            <td>No artificial latency added</td>
        </tr>
    </tbody>
</table>

## Results

This page lists results only for the Gravitee versions we have benchmarked. If a version is not listed, we have not benchmarked it. If you need a benchmark for a version that is not listed, [contact Gravitee](https://www.gravitee.io/contact-us).

Select a minor version, and then select a maintenance release to see its results. Each result table reports the following metrics.

<table>
    <thead>
        <tr>
            <th width="260">Metric</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>TPS</td>
            <td>Transactions per second</td>
        </tr>
        <tr>
            <td>Average (ms)</td>
            <td>Average response time</td>
        </tr>
        <tr>
            <td>P95 (ms)</td>
            <td>95th percentile response time. 95% of requests completed within this time.</td>
        </tr>
        <tr>
            <td>P99 (ms)</td>
            <td>99th percentile response time. 99% of requests completed within this time.</td>
        </tr>
        <tr>
            <td>CPU (%)</td>
            <td>Gateway CPU usage, as a percentage of the 4 vCPU allocated to it</td>
        </tr>
    </tbody>
</table>

Average, P95, and P99 are total end-to-end response times, measured by the client on the load generator cluster. Each one covers the full round trip, including the Gateway's request to the backend.

{% hint style="warning" %}
Each figure comes from a single run, so small differences between releases fall within the range that run-to-run variation can produce. Treat them as a record of each release rather than as a measured trend. Repeat runs are planned for future results.
{% endhint %}

{% tabs %}
{% tab title="4.12" %}
{% tabs %}
{% tab title="4.12.19" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">16,900</td>
            <td align="right">4.63</td>
            <td align="right">5.62</td>
            <td align="right">8.01</td>
            <td align="right">75</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">16,800</td>
            <td align="right">4.65</td>
            <td align="right">5.66</td>
            <td align="right">7.96</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">15,000</td>
            <td align="right">4.77</td>
            <td align="right">5.70</td>
            <td align="right">7.89</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">13,500</td>
            <td align="right">5.04</td>
            <td align="right">6.15</td>
            <td align="right">8.15</td>
            <td align="right">77</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% tab title="4.12.20" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">16,900</td>
            <td align="right">4.62</td>
            <td align="right">5.75</td>
            <td align="right">9.14</td>
            <td align="right">82</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">16,500</td>
            <td align="right">4.73</td>
            <td align="right">5.92</td>
            <td align="right">9.48</td>
            <td align="right">85</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">15,100</td>
            <td align="right">4.75</td>
            <td align="right">5.76</td>
            <td align="right">9.12</td>
            <td align="right">82</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">13,500</td>
            <td align="right">5.06</td>
            <td align="right">6.29</td>
            <td align="right">9.18</td>
            <td align="right">80</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% tab title="4.12.21" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">16,700</td>
            <td align="right">4.64</td>
            <td align="right">5.88</td>
            <td align="right">9.21</td>
            <td align="right">76</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">16,500</td>
            <td align="right">4.69</td>
            <td align="right">5.93</td>
            <td align="right">9.30</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">15,000</td>
            <td align="right">4.76</td>
            <td align="right">5.84</td>
            <td align="right">9.07</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">13,200</td>
            <td align="right">5.17</td>
            <td align="right">6.60</td>
            <td align="right">9.53</td>
            <td align="right">77</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% tab title="4.12.22" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">16,400</td>
            <td align="right">4.73</td>
            <td align="right">5.80</td>
            <td align="right">9.16</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">16,400</td>
            <td align="right">4.73</td>
            <td align="right">5.81</td>
            <td align="right">9.11</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">15,100</td>
            <td align="right">4.79</td>
            <td align="right">5.63</td>
            <td align="right">8.91</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">13,100</td>
            <td align="right">5.21</td>
            <td align="right">6.46</td>
            <td align="right">9.31</td>
            <td align="right">77</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% tab title="4.12.23" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">17,700</td>
            <td align="right">4.39</td>
            <td align="right">5.57</td>
            <td align="right">9.08</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">17,500</td>
            <td align="right">4.43</td>
            <td align="right">5.60</td>
            <td align="right">9.05</td>
            <td align="right">82</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">15,500</td>
            <td align="right">4.63</td>
            <td align="right">5.49</td>
            <td align="right">8.71</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">14,100</td>
            <td align="right">4.80</td>
            <td align="right">6.22</td>
            <td align="right">9.22</td>
            <td align="right">76</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% endtabs %}
{% endtab %}

{% tab title="4.13" %}
{% tabs %}
{% tab title="4.13.0" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">16,400</td>
            <td align="right">4.73</td>
            <td align="right">5.85</td>
            <td align="right">9.61</td>
            <td align="right">79</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">16,400</td>
            <td align="right">4.73</td>
            <td align="right">5.88</td>
            <td align="right">9.84</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">15,500</td>
            <td align="right">4.58</td>
            <td align="right">5.67</td>
            <td align="right">8.99</td>
            <td align="right">81</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">13,200</td>
            <td align="right">5.13</td>
            <td align="right">6.35</td>
            <td align="right">9.45</td>
            <td align="right">77</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% tab title="4.13.1" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">16,400</td>
            <td align="right">4.73</td>
            <td align="right">5.89</td>
            <td align="right">9.63</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">16,400</td>
            <td align="right">4.74</td>
            <td align="right">5.86</td>
            <td align="right">9.70</td>
            <td align="right">79</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">14,900</td>
            <td align="right">4.77</td>
            <td align="right">5.65</td>
            <td align="right">8.84</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">13,400</td>
            <td align="right">5.13</td>
            <td align="right">6.22</td>
            <td align="right">9.16</td>
            <td align="right">77</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% tab title="4.13.2" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">16,900</td>
            <td align="right">4.57</td>
            <td align="right">5.96</td>
            <td align="right">10.20</td>
            <td align="right">83</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">17,600</td>
            <td align="right">4.37</td>
            <td align="right">5.79</td>
            <td align="right">9.71</td>
            <td align="right">83</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">15,200</td>
            <td align="right">4.68</td>
            <td align="right">5.72</td>
            <td align="right">9.36</td>
            <td align="right">80</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">13,100</td>
            <td align="right">5.13</td>
            <td align="right">6.53</td>
            <td align="right">9.88</td>
            <td align="right">80</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% tab title="4.13.3" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">16,100</td>
            <td align="right">4.80</td>
            <td align="right">5.94</td>
            <td align="right">9.72</td>
            <td align="right">80</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">16,400</td>
            <td align="right">4.73</td>
            <td align="right">5.89</td>
            <td align="right">9.85</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">14,800</td>
            <td align="right">4.80</td>
            <td align="right">5.75</td>
            <td align="right">9.46</td>
            <td align="right">78</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">13,100</td>
            <td align="right">5.15</td>
            <td align="right">6.34</td>
            <td align="right">9.35</td>
            <td align="right">77</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% tab title="4.13.4" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">16,400</td>
            <td align="right">4.73</td>
            <td align="right">5.82</td>
            <td align="right">9.60</td>
            <td align="right">80</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">16,400</td>
            <td align="right">4.74</td>
            <td align="right">5.88</td>
            <td align="right">9.78</td>
            <td align="right">80</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">14,700</td>
            <td align="right">4.85</td>
            <td align="right">5.82</td>
            <td align="right">9.40</td>
            <td align="right">81</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">12,900</td>
            <td align="right">5.23</td>
            <td align="right">6.41</td>
            <td align="right">9.35</td>
            <td align="right">80</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% endtabs %}
{% endtab %}

{% tab title="4.14" %}
{% tabs %}
{% tab title="4.14.0" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">16,500</td>
            <td align="right">4.70</td>
            <td align="right">5.89</td>
            <td align="right">9.87</td>
            <td align="right">80</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">16,400</td>
            <td align="right">4.71</td>
            <td align="right">5.90</td>
            <td align="right">10.00</td>
            <td align="right">81</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">15,100</td>
            <td align="right">4.71</td>
            <td align="right">5.56</td>
            <td align="right">9.31</td>
            <td align="right">79</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">13,400</td>
            <td align="right">5.06</td>
            <td align="right">6.23</td>
            <td align="right">9.42</td>
            <td align="right">76</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% tab title="4.14.4" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">16,200</td>
            <td align="right">4.78</td>
            <td align="right">6.02</td>
            <td align="right">9.85</td>
            <td align="right">80</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">16,100</td>
            <td align="right">4.78</td>
            <td align="right">6.13</td>
            <td align="right">9.98</td>
            <td align="right">81</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">14,900</td>
            <td align="right">4.79</td>
            <td align="right">5.72</td>
            <td align="right">9.60</td>
            <td align="right">79</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">13,100</td>
            <td align="right">5.14</td>
            <td align="right">6.35</td>
            <td align="right">9.52</td>
            <td align="right">77</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% tab title="4.14.15" %}
<table>
    <thead>
        <tr>
            <th width="225">Scenario</th>
            <th width="72" align="right">TPS</th>
            <th width="80" align="right">Average<br>(ms)</th>
            <th width="58" align="right">P95<br>(ms)</th>
            <th width="58" align="right">P99<br>(ms)</th>
            <th width="55" align="right">CPU<br>(%)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Keyless</td>
            <td align="right">16,800</td>
            <td align="right">4.60</td>
            <td align="right">5.61</td>
            <td align="right">9.28</td>
            <td align="right">82</td>
        </tr>
        <tr>
            <td>API Key</td>
            <td align="right">16,400</td>
            <td align="right">4.72</td>
            <td align="right">5.74</td>
            <td align="right">9.43</td>
            <td align="right">83</td>
        </tr>
        <tr>
            <td>OAuth 2.0</td>
            <td align="right">15,400</td>
            <td align="right">4.61</td>
            <td align="right">5.41</td>
            <td align="right">8.82</td>
            <td align="right">82</td>
        </tr>
        <tr>
            <td>Keyless with Rate Limit policy</td>
            <td align="right">13,700</td>
            <td align="right">4.93</td>
            <td align="right">5.93</td>
            <td align="right">8.60</td>
            <td align="right">79</td>
        </tr>
    </tbody>
</table>
{% endtab %}

{% endtabs %}
{% endtab %}

{% endtabs %}
