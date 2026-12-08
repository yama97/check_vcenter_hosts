# check_vcenter_hosts

A lightweight Nagios plugin for monitoring ESXi hosts managed by VMware vCenter.

The plugin connects to the vCenter API and checks:

- Number of ESXi hosts registered in vCenter
- ESXi host connection state
- ESXi host power state
- Overall host health

The plugin uses only the Python 3 standard library. No additional Python packages or VMware SDKs are required.

## Monitoring Modes

The plugin supports three monitoring modes:

| Mode | Option | Condition for OK |
|---|---|---|
| Default | None | At least one registered host, and all hosts are healthy |
| Exact count | `-e 10` | Exactly 10 registered hosts, all healthy |
| Healthy range | `-r 5:10` | Between 5 and 10 healthy hosts, inclusive |

A healthy host is an ESXi host that is both
`CONNECTED` and `POWERED_ON`.

In healthy range mode, the number of registered hosts is not checked.
For example, `-r 9:9` requires exactly 9 healthy hosts,
regardless of the number of registered hosts.

The `-e` and `-r` options are mutually exclusive.
Both may be omitted to use the default mode.

## Features

- Nagios-compatible return codes
- Checks whether all registered ESXi hosts are healthy
- Supports an exact registered host count
- Supports an acceptable range of healthy ESXi hosts
- Checks both `CONNECTED` and `POWERED_ON` states
- Outputs Nagios performance data
- Supports legacy and current vCenter REST APIs
- No `pyVmomi` or other external Python modules required
- Tested with VMware vCenter 6.5, 7, and 8

## Requirements

- Python 3
- VMware vCenter
- Nagios Core or another monitoring system compatible with Nagios plugins

## API Support

| vCenter | API mode | API endpoint | Status |
|---|---|---|---|
| vCenter 6.5 | `rest` | `/rest/...` | Tested |
| vCenter 7 | `api` | `/api/...` | Tested |
| vCenter 8 | `api` | `/api/...` | Tested |
| Other versions | `auto` | Automatic detection | Available |

The following API modes can be selected:

- `--api rest` - Legacy REST API
- `--api api` - Current vCenter API
- `--api auto` - Try the current API first, then the legacy REST API

For production monitoring, explicitly specifying `rest` or `api` is recommended.

## Installation

Copy the plugin to the local Nagios plugin directory:

~~~bash
sudo mkdir -p /usr/local/lib/nagios/plugins

sudo cp check_vcenter_hosts.py \
    /usr/local/lib/nagios/plugins/

sudo chmod 755 \
    /usr/local/lib/nagios/plugins/check_vcenter_hosts.py
~~~

## Credential File

Create a JSON credential file.

Example:

~~~json
{
    "username": "administrator@example.local",
    "password": "PASSWORD"
}
~~~

For example, save it as:

~~~text
/etc/nagios4/private/vcenter.json
~~~

Set appropriate permissions:

~~~bash
sudo mkdir -p /etc/nagios4/private

sudo chown root:nagios \
    /etc/nagios4/private/vcenter.json

sudo chmod 640 \
    /etc/nagios4/private/vcenter.json
~~~


An example credential file is included in this repository:

~~~text
vcenter.json.example
~~~

Copy it and edit the credentials as necessary:

~~~bash
cp vcenter.json.example vcenter.json
~~~


## Usage

General syntax:

~~~bash
./check_vcenter_hosts.py \
    -H VCENTER \
    -f CREDENTIAL_FILE \
    -e EXPECTED_HOSTS \
    --api API_MODE
~~~

### vCenter 6.5

Use the legacy REST API:

~~~bash
./check_vcenter_hosts.py \
    -H vcenter.example.com \
    -f ./vcenter.json \
    -e 10 \
    --api rest
~~~

### vCenter 7 or 8

Use the current API:

~~~bash
./check_vcenter_hosts.py \
    -H vcenter.example.com \
    -f ./vcenter.json \
    -e 5 \
    --api api
~~~

### Automatic API Detection

The plugin can automatically try both API types:

~~~bash
./check_vcenter_hosts.py \
    -H vcenter.example.com \
    -f ./vcenter.json \
    -e 5 \
    --api auto
~~~

`auto` is the default API mode, so the following is equivalent:

~~~bash
./check_vcenter_hosts.py \
    -H vcenter.example.com \
    -f ./vcenter.json \
    -e 5
~~~

For production monitoring, explicitly selecting the API mode is recommended to avoid unnecessary fallback attempts.

## Example Output

Normal operation:

~~~text
VCENTER OK - 5/5 hosts connected and powered on; api=api | 'hosts_total'=5 'hosts_connected'=5 'hosts_powered_on'=5 'hosts_ok'=5
~~~

If the expected host count is 6 but only 5 hosts are registered:

~~~text
VCENTER CRITICAL - 5 hosts registered, expected 6; 5 connected, 5 powered on; api=api | 'hosts_total'=5 'hosts_connected'=5 'hosts_powered_on'=5 'hosts_ok'=5
~~~

In default and exact count modes, if one or more ESXi hosts
are unhealthy, the plugin returns `CRITICAL`.

In healthy range mode, the plugin returns `OK` if the number of
healthy hosts is within the specified range, even if some
registered hosts are unhealthy.

For example, if 9 out of 10 registered hosts are healthy,
`-r 5:10` returns:

~~~text
VCENTER OK - 9/10 hosts OK; expected 5:10; api=rest; esxi10.example.com(NOT_RESPONDING,UNKNOWN) | 'hosts_total'=10 'hosts_connected'=9 'hosts_powered_on'=9 'hosts_ok'=9
~~~

Unhealthy host names and states are included in the output
even when the plugin returns `OK` in healthy range mode.

Example:

~~~text
VCENTER CRITICAL - 4/5 hosts OK; api=api; esxi03.example.com(DISCONNECTED,POWERED_ON)
~~~

## Command Line Options

~~~text
-H, --host
    vCenter hostname or IP address

-f, --credential-file
    JSON file containing the username and password

-e, --expected
    Expected number of ESXi hosts (all must be healthy)

-r, --healthy-range
    Acceptable range of healthy ESXi hosts (e.g. 5:10, inclusive)

    If neither -e nor -r is specified,
    check all registered hosts.

--api {rest,api,auto}
    vCenter API mode

    rest : Legacy REST API
    api  : Current vCenter API
    auto : Automatic detection

-t, --timeout
    API timeout in seconds
    Default: 10

--verify-cert
    Enable TLS certificate verification

-h, --help
    Show help

-V, --version
    Show plugin version
~~~

You can also display the command-line help with:

~~~bash
./check_vcenter_hosts.py --help
~~~

## Nagios Configuration

### Command Definition

Example Nagios command definition:

~~~text
define command {
    command_name    check_vcenter_hosts
    command_line    /usr/local/lib/nagios/plugins/check_vcenter_hosts.py -H '$HOSTADDRESS$' -f /etc/nagios4/private/vcenter.json -e '$ARG1$' --api '$ARG2$'
}
~~~

In this example:

- `$HOSTADDRESS$` is the vCenter hostname or IP address
- `$ARG1$` is the expected number of ESXi hosts
- `$ARG2$` is the API mode (`rest` or `api`)

### Service Definition

Example service definition for five ESXi hosts using the current API:

~~~text
define service {
    use                     generic-service
    host_name               vcenter
    service_description     vCenter ESXi Host Status
    check_command           check_vcenter_hosts!5!api
    check_interval          5
    retry_interval          1
    max_check_attempts      3
}
~~~

For vCenter 6.5 using the legacy REST API:

~~~text
check_command    check_vcenter_hosts!10!rest
~~~

For vCenter 7 or 8 using the current API:

~~~text
check_command    check_vcenter_hosts!5!api
~~~

### Alternative Monitoring Modes

The preceding Nagios configuration uses exact count mode.

For healthy range mode, create a separate command definition
using `-r $ARG1$` instead of `-e $ARG1$`.
For example, name the command `check_vcenter_hosts_range`.

The corresponding service configuration is:

~~~text
check_command    check_vcenter_hosts_range!5:10!api
~~~

For default mode, create a command definition without
either `-e` or `-r` and adjust the API mode argument accordingly.

The existing exact count command definition can remain unchanged.

## Nagios Return Codes

| Code | State | Meaning |
|---|---|---|
| 0 | OK | Conditions of the selected monitoring mode are satisfied |
| 1 | WARNING | Reserved |
| 2 | CRITICAL | Monitoring conditions are not satisfied, or API failure |
| 3 | UNKNOWN | Invalid configuration or unexpected response |

## Performance Data

The plugin outputs the following Nagios performance data:

- `hosts_total`
- `hosts_connected`
- `hosts_powered_on`
- `hosts_ok`

Example:

~~~text
'hosts_total'=5 'hosts_connected'=5 'hosts_powered_on'=5 'hosts_ok'=5
~~~

These values can be used by Nagios-compatible performance data processing and graphing systems.

## TLS Certificate Verification

By default, TLS certificate verification is disabled to support vCenter installations using self-signed certificates.

To enable certificate verification:

~~~bash
./check_vcenter_hosts.py \
    -H vcenter.example.com \
    -f ./vcenter.json \
    -e 5 \
    --api api \
    --verify-cert
~~~

When `--verify-cert` is enabled, the monitoring server must trust the certificate presented by vCenter.

## Security

The credential file contains a vCenter username and password.

Recommended permissions:

~~~text
Owner: root
Group: nagios
Mode:  0640
~~~

## Tested Environments

The plugin has been tested with:

- VMware vCenter 6.5 using the legacy `/rest` API
- VMware vCenter 7 using the `/api` API
- VMware vCenter 8 using the `/api` API
- Python 3
- Nagios Core 4

## Repository

Project repository:

https://github.com/yama97/check_vcenter_hosts

## License

This project is licensed under the MIT License.

See [LICENSE](LICENSE) for details.
