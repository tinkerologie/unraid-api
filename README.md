# unraid-api

[![PyPI version](https://badge.fury.io/py/unraid-api.svg)](https://badge.fury.io/py/unraid-api)
[![Python versions](https://img.shields.io/pypi/pyversions/unraid-api.svg)](https://pypi.org/project/unraid-api/)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![codecov](https://codecov.io/gh/tinkerologie/unraid-api/graph/badge.svg?token=QY61Z24GNZ)](https://codecov.io/gh/tinkerologie/unraid-api)

This library is an async Python client for the Unraid GraphQL API.

## Features

- **Async/await**: The client uses `aiohttp`. Operations do not block the event loop.
- **Home Assistant support**: The client accepts an external `aiohttp.ClientSession`.
- **Security**: The client sends values as GraphQL variables. It does not put values into query strings.
- **Type hints**: The package has full type hints and a `py.typed` marker (PEP 561).
- **Pydantic models**: The models parse the response data into typed objects.
- **SSL discovery**: The client finds the correct URL for the Unraid "No", "Yes", and "Strict" SSL modes.
- **Redirects**: The client follows redirects to myunraid.net for remote access.

## Installation

```bash
pip install unraid-api
```

## Quick Start

```python
import asyncio
from unraid_api import UnraidClient


async def main():
    async with UnraidClient("192.168.1.100", "your-api-key") as client:
        # Test connection
        if await client.test_connection():
            print("Connected!")

            # Get version info
            version = await client.get_version()
            print(f"Unraid {version['unraid']}, API {version['api']}")


asyncio.run(main())
```

## Usage Examples

### Basic Queries

```python
async with UnraidClient(host, api_key) as client:
    # Custom GraphQL query
    result = await client.query("""
        query {
            info {
                os { hostname uptime }
                cpu { name cores threads }
                memory { total used }
            }
        }
    """)
    print(result["info"]["os"]["hostname"])
```

### Docker Container Control

```python
async with UnraidClient(host, api_key) as client:
    # Start a container
    await client.start_container("container:plex")

    # Stop a container
    await client.stop_container("container:plex")

    # Native restart when available; stop/wait/start on older schemas
    await client.restart_container("container:plex")
```

### VM Management

```python
async with UnraidClient(host, api_key) as client:
    # Start a VM
    await client.start_vm("vm:windows-11")

    # Stop a VM
    await client.stop_vm("vm:windows-11")
```

### Array Operations

```python
async with UnraidClient(host, api_key) as client:
    # Start/stop array
    await client.start_array()
    await client.stop_array()

    # Parity check
    await client.start_parity_check(correct=True)
    await client.pause_parity_check()
    await client.resume_parity_check()
    await client.cancel_parity_check()

    # Disk spin control
    await client.spin_up_disk("disk:1")
    await client.spin_down_disk("disk:1")
```

To start an encrypted array, replace `start_array()` in the example above with one of these calls:

- `start_array(decryption_password=password)`
- `start_array(decryption_keyfile=keyfile_contents)`

Give the keyfile contents as a data URL or as raw base64. Use HTTPS with certificate verification.
For private certificates, configure system trust roots, `SSL_CERT_FILE`, or `SSL_CERT_DIR`.

Configure the canonical HTTPS hostname and port.
For an encrypted start, the client does not do HTTP discovery and does not use cached destinations.
Before the client sends decryption values, it rejects HTTP destinations and redirects to a different server or port.
The client checks certificate trust also when you supply a session.

### Session Injection (Home Assistant)

```python
import aiohttp
from unraid_api import UnraidClient


async def setup_client(session: aiohttp.ClientSession):
    """Use shared session from Home Assistant."""
    client = UnraidClient(
        host="192.168.1.100",
        api_key="your-api-key",
        session=session,  # Injected session won't be closed by client
        verify_ssl=False,
    )
    return client
```

### Real-Time Subscriptions (WebSocket)

```python
async with UnraidClient(host, api_key) as client:
    # Stream CPU metrics
    async for cpu in client.subscribe_cpu_metrics():
        print(f"CPU: {cpu.percentTotal}%")

    # Stream Docker container stats
    async for stats in client.subscribe_container_stats("container:plex"):
        print(f"CPU: {stats.cpuPercent}%, Mem: {stats.memUsage}")

    # Generic subscription with custom query
    async for data in client.subscribe("subscription { arraySubscription { state } }"):
        print(f"Array state: {data['state']}")
```

A subscription raises `UnraidTimeoutError` after `timeout * 10` seconds without a message. The default is 300 seconds. This can occur on a quiet server for events that do not occur frequently, for example notifications or UPS changes. Catch the exception. Then connect again.

## Pydantic Models

Use typed models to read response data.

```python
from unraid_api.models import DockerContainer, VmDomain, UnraidArray

# Parse container data
container = DockerContainer(**container_data)
print(f"{container.name}: {container.state}")

# Parse array data
array = UnraidArray(**array_data)
print(f"Array: {array.state}, Capacity: {array.capacity.usage_percent}%")
```

## Exception Handling

```python
from unraid_api import UnraidClient
from unraid_api.exceptions import (
    UnraidAPIError,
    UnraidAuthenticationError,
    UnraidConnectionError,
    UnraidSSLError,
    UnraidTimeoutError,
)

async with UnraidClient(host, api_key) as client:
    try:
        await client.query("query { online }")
    except UnraidAuthenticationError:
        print("Invalid API key")
    except UnraidSSLError:
        print("SSL certificate verification failed")
    except UnraidConnectionError:
        print("Cannot reach server")
    except UnraidTimeoutError:
        print("Request timed out")
    except UnraidAPIError as e:
        print(f"API error: {e}")
```

## API Reference

### UnraidClient

#### Core Methods

| Method | Description |
|--------|-------------|
| `test_connection()` | Tests the connection to the server. |
| `get_version()` | Gets the Unraid version and the API version. |
| `supports_standby_safe_temperature_metrics(version=None)` | Returns `True` for API 4.37.6 and later. Returns `False` for unknown versions. |
| `get_server_info()` | Gets the server data for device registration. |
| `query(query, variables)` | Runs a GraphQL query. |
| `mutate(mutation, variables)` | Runs a GraphQL mutation. |

#### High-Level Typed Methods (Pydantic Models)

| Method | Returns | Description |
|--------|---------|-------------|
| `get_system_metrics()` | `SystemMetrics` | CPU, memory, temperature, power, and uptime. |
| `get_system_metrics_safe()` | `SystemMetrics` | Same as `get_system_metrics()`, but without temperature sensors. This method does not wake disks that are in standby. |
| `typed_get_array()` | `UnraidArray` | Array state, capacity, and disks. |
| `typed_get_containers()` | `list[DockerContainer]` | All Docker containers. |
| `typed_get_containers_safe()` | `list[DockerContainer]` | Same as `typed_get_containers()`, but without the expensive fields (container sizes, mounts, and network settings). Use this method for frequent polling. |
| `typed_get_vms()` | `list[VmDomain]` | All virtual machines. |
| `typed_get_ups_devices()` | `list[UPSDevice]` | UPS devices with battery data. |
| `typed_get_shares()` | `list[Share]` | User shares with usage. |
| `get_notification_overview()` | `NotificationOverview` | Notification counts. |
| `typed_get_vars()` | `Vars` | System configuration variables. |
| `typed_get_registration()` | `Registration` | License data. |
| `typed_get_services()` | `list[Service]` | Status of the system services. |
| `typed_get_flash()` | `Flash` | Flash drive data. |
| `typed_get_owner()` | `Owner` | Owner data. |
| `typed_get_plugins()` | `list[Plugin]` | Installed API plugins. |
| `typed_get_docker_networks()` | `list[DockerNetwork]` | Docker networks. |
| `typed_get_log_files()` | `list[LogFile]` | Available log files. |
| `typed_get_cloud()` | `Cloud` | **Deprecated.** Cloud status. |
| `typed_get_connect()` | `Connect` | **Deprecated.** Connect configuration. |
| `typed_get_remote_access()` | `RemoteAccess` | **Deprecated.** Remote access settings. |
| `get_container_update_statuses()` | `list[ContainerUpdateStatus]` | Available updates for Docker containers. |
| `get_ups_configuration()` | `UPSConfiguration` | UPS hardware and software configuration. |
| `get_display_settings()` | `DisplaySettings` | Display and temperature settings. |
| `get_docker_port_conflicts()` | `DockerPortConflicts` | Docker LAN port conflicts. |
| `get_temperature_metrics()` | `TemperatureMetrics` | Temperature sensors, limits, and summary. |
| `get_network_metrics()` | `list[NetworkMetrics]` | Throughput, packet, and error counters for each network interface (API 4.35.0+). |

#### Standby-safe temperature metrics

Unraid API 4.37.6 and later do not wake disks in standby when they read
`metrics.temperature` or stream `systemMetricsTemperature`. Earlier API versions wake these disks.

Do these steps at setup:

1. Call `check_compatibility()` or `get_version()` one time.
2. Give the result to `supports_standby_safe_temperature_metrics(version)`.
3. If the result is `True`, poll `get_system_metrics()`. Consumers such as `ha-unraid` can also enable temperature sensors.
4. If the result is `False`, poll `get_system_metrics_safe()`.

```python
version = await client.check_compatibility()
if await client.supports_standby_safe_temperature_metrics(version):
    metrics = await client.get_system_metrics()
else:
    metrics = await client.get_system_metrics_safe()
```

The helper compares only the API version. It returns `False` for unknown versions and does not keep a cache.
Check the version again after you connect again or upgrade the API plugin.
Use `get_array_disks()` for polling. Do not poll `get_physical_disks()`. On API 4.37.6, the query wakes disks also with `include_smart=False`. See [unraid/api#2105](https://github.com/unraid/api/issues/2105).

`restart_container()` returns raw `docker.restart` data on the native path. On the fallback path, it returns `docker.start` data.
Its `delay` argument applies only to the fallback path. If introspection fails, the permissive capability policy lets the client try a native restart.
`typed_get_vms()` requests `uuid` when introspection confirms support. If the schema is unknown, it does not request `uuid`, so that it can list the VMs.

Unraid API 4.37.8 and later refuse schema introspection when the developer sandbox is off. The client then uses the current schema. It assumes support for all fields that are not in `RETIRED_FIELDS`, so it requests VM UUIDs. If the Docker or VM service fails, the reader raises `UnraidAPIError`.

Plugin and language installs change the server. To monitor the operation that the install returns, use `subscribe_plugin_install_updates(operation.id)`.
`remove_array_disk()` emits `DeprecationWarning`. It rejects servers that do not have the retired mutation.
Use the Unraid Core storage workflow.

#### Raw Data Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `get_array_status()` | `dict` | Array state and capacity. |
| `get_disks()` | `list[dict]` | Physical disks. |
| `get_shares()` | `list[dict]` | User shares. |
| `get_containers()` | `list[dict]` | Docker containers. |
| `get_vms()` | `list[dict]` | Virtual machines. |
| `get_ups_status()` | `list[dict]` | UPS devices. |
| `get_notifications()` | `dict` | Raw notification overview and list. |
| `typed_get_notifications()` | `list[Notification]` | One filtered page of notifications, with normalized timestamps. The reader ignores malformed items. It raises `UnraidAPIError` if the page is missing or not valid. |
| `get_parity_history()` | `list[dict]` | Parity check history. |
| `get_services()` | `list[dict]` | System services. |
| `get_plugins()` | `list[dict]` | Installed plugins. |
| `get_docker_networks()` | `list[dict]` | Docker networks. |
| `get_log_files()` | `list[dict]` | Log files. |
| `get_log_file(path)` | `dict` | Contents of a log file. |

#### Control Methods

| Method | Description |
|--------|-------------|
| `start_container(id)` | Starts a Docker container. |
| `stop_container(id)` | Stops a Docker container. |
| `restart_container(id)` | Uses the native restart if the API supports it. If not, stops the container, waits, and starts it. |
| `start_vm(id)` | Starts a VM. |
| `stop_vm(id)` | Stops a VM correctly (graceful shutdown). |
| `force_stop_vm(id)` | Stops a VM immediately. |
| `pause_vm(id)` | Pauses a VM. |
| `resume_vm(id)` | Resumes a paused VM. |
| `start_array(decryption_password=..., decryption_keyfile=...)` | Starts the array. For an encrypted array, use a password or the keyfile contents (data URL or base64). |
| `stop_array()` | Stops the disk array. |
| `remove_array_disk(id)` | Deprecated. Use the Unraid Core storage workflow. |
| `install_plugin(url, name=..., forced=...)` | Installs plugin software. Returns `PluginInstallOperation`. |
| `install_language(url, name=..., forced=...)` | Installs a language pack from its URL. Returns `PluginInstallOperation`. |
| `start_parity_check(correct)` | Starts a parity check. |
| `pause_parity_check()` | Pauses the parity check. |
| `resume_parity_check()` | Resumes the parity check. |
| `cancel_parity_check()` | Cancels the parity check. |
| `spin_up_disk(id)` | Spins up the disk. |
| `spin_down_disk(id)` | Spins down the disk. |
| `update_container(id)` | Updates the container to the latest image. |
| `update_containers(ids)` | Updates the selected containers (API 4.35.0+). |
| `update_all_containers()` | Updates each container that has an available update (API 4.35.0+). |
| `update_container_autostart(entries)` | Updates the autostart configuration of the containers (API 4.37.0+). |
| `refresh_docker_digests()` | Checks the remote image digests again ("check for updates", API 4.35.0+). |

#### Subscription Methods (WebSocket)

| Method | Yields | Description |
|--------|--------|-------------|
| `subscribe(subscription, variables)` | `dict` | Generic GraphQL subscription (async generator). |
| `subscribe_container_stats(container_id)` | `DockerContainerStats` | Real-time resource metrics for a Docker container. |
| `subscribe_cpu_metrics()` | `CpuMetrics` | CPU usage for each core and in total. |
| `subscribe_cpu_telemetry()` | `CpuTelemetryMetrics` | CPU power and temperature. |
| `subscribe_memory_metrics()` | `MemoryMetrics` | System memory usage. |
| `subscribe_ups_updates()` | `dict` | Changes to the UPS state (raw). |
| `subscribe_array_updates()` | `ArraySubscriptionUpdate` | Changes to the array state and capacity. |
| `subscribe_temperature_metrics()` | `TemperatureMetrics` | Updates from the temperature sensors. |
| `subscribe_network_metrics()` | `list[NetworkMetrics]` | Metrics for each network interface (API 4.35.0+). |

### Models

#### System Models

- `ServerInfo`: Server data for Home Assistant device registration.
- `SystemInfo`: System data.
- `SystemMetrics`: CPU, memory, temperature, power, and uptime metrics. Includes `TemperatureMetrics`.
- `Vars`: System configuration variables.
- `Registration`: License and registration data.
- `Flash`: Flash drive data.
- `Owner`: Server owner data.

#### Storage Models

- `UnraidArray`: Array state and disks.
- `ArrayDisk`: One array disk.
- `ArrayCapacity`: Capacity calculations.
- `PhysicalDisk`: Physical disk details (serialNum, firmwareRevision, partitions).
- `DiskPartition`: Disk partition data (name, fsType, size).
- `Share`: User share with usage and comment.

#### Docker and VM Models

- `DockerContainer`: Container with ports, state, mounts, Tailscale, and template ports.
- `DockerNetwork`: Docker network configuration.
- `VmDomain`: Virtual machine (id, name, state, and optional uuid).
- `TailscaleStatus`: Tailscale hostname, DNS name, and online status.
- `ContainerTemplatePort`: Template port configuration.
- `ContainerUpdateStatus`: Available updates for a container.
- `DockerPortConflicts`: Port conflicts.

#### Service Models

- `Service`: Status of a system service.
- `UPSDevice`: UPS with battery and power data.
- `UPSConfiguration`: UPS hardware and software configuration.
- `Plugin`: Data for an installed plugin.
- `LogFile`: Log file metadata.
- `LogFileContent`: Log file contents.
- `DisplaySettings`: Display settings and temperature limits.
- `KeyFile`: Location and contents of the registration key file.

#### Network Models (Deprecated)

The live API does not have these models now.

- `Cloud`: Unraid Connect cloud status. Deprecated.
- `Connect`: Connect configuration. Deprecated.
- `RemoteAccess`: Remote access settings. Deprecated.

#### Notification Models

- `Notification`: System notification (with link, type, and formattedTimestamp).
- `NotificationOverview`: Notification counts.
- `NotificationOverviewCounts`: Notification counts for each importance level.

#### Subscription Models

- `CpuCore`: CPU usage for one core (percentTotal, percentUser, percentSystem, percentIdle, percentNice, percentIrq, percentGuest, percentSteal).
- `CpuMetrics`: CPU usage, with data for each core.
- `CpuTelemetryMetrics`: CPU power and temperature.
- `MemoryUtilization`: All memory data (total, used, free, available, active, buffcache, and swap).
- `MemoryMetrics`: Total, used, and free system memory.
- `ArraySubscriptionUpdate`: Updates to the array state and capacity.
- `DockerContainerStats`: Real-time resource metrics for a container.
- `TemperatureMetrics`: Temperature sensors with a summary and data for each sensor.
- `TemperatureSensor`: One sensor with its reading, limits, and status helpers.
- `TemperatureReading`: Temperature value, unit, and status.
- `TemperatureSummary`: Average, hottest, coolest, and the number of warning and critical sensors.
- `SensorType`: Enum. CPU_PACKAGE, CPU_CORE, DISK, NVME, CUSTOM.
- `TemperatureUnit`: Enum. CELSIUS, FAHRENHEIT.
- `TemperatureStatus`: Enum. NORMAL, WARNING, CRITICAL, UNKNOWN.

### Exceptions

| Exception | Parent | Description |
|-----------|--------|-------------|
| `UnraidAPIError` | `Exception` | Base exception for all API errors. |
| `UnraidConnectionError` | `UnraidAPIError` | Connection failures. |
| `UnraidSSLError` | `UnraidConnectionError` | SSL certificate verification failures. |
| `UnraidAuthenticationError` | `UnraidAPIError` | Authentication failures (API key not valid). |
| `UnraidTimeoutError` | `UnraidAPIError` | Request timeout. |

**Note:** `UnraidSSLError` is a subclass of `UnraidConnectionError`. You can catch it with each of the two exception types. This keeps backward compatibility.

## Requirements

- Python 3.11 or later. The project tests Python 3.11 to 3.15.
- Unraid 7.2.4 or later, with the latest Unraid API.
- An API key with the necessary permissions.

## Development

```bash
# Clone repository
git clone https://github.com/tinkerologie/unraid-api.git
cd unraid-api

# Install dependencies with uv
uv sync --all-extras

# Run tests
uv run pytest tests/ -v --cov=src/unraid_api

# Lint and type check
uv run ruff check .
uv run ruff format .
uv run mypy src/
```

## License

Apache License 2.0. See [LICENSE](LICENSE) for details. Earlier releases use the MIT license. See [NOTICE](NOTICE).

## Contributing

We accept contributions. Before you send a contribution, do these steps:

1. Write the tests first (TDD).
2. Make sure that `ruff check . && mypy src/` shows no errors.
3. Use GraphQL variables. Do not put values into query strings.

## Links

- [Official Unraid API Repository](https://github.com/unraid/api)
- [GraphQL API Reference](UNRAIDAPI.md)
- [PyPI Package](https://pypi.org/project/unraid-api/)

## Domain and architecture

Use [GLOSSARY.md](GLOSSARY.md) for project terms. To find architecture decisions and links to their sources, see
[docs/adr/README.md](docs/adr/README.md).
