# Navimow for Home Assistant

This is a custom integration for Home Assistant designed to monitor and control Navimow robotic mowers.

## Purpose
The primary purpose of this component is to bridge Navimow robotic mowers with Home Assistant. It provides real-time state monitoring and allows control over the mowers directly within the Home Assistant interface.

## Installation & Setup

1. **Prerequisites:**
   - Home Assistant version **2026.1.0** or newer.
   - A valid Navimow account capable of signing into the official app.

2. **HACS Installation:**
   This integration is currently installed as a custom repository via the Home Assistant Community Store (HACS).
   - Navigate to HACS -> Integrations -> Top-right menu -> **Custom repositories**.
   - Add Repository: `https://github.com/segwaynavimow/NavimowHA`.
   - Category: **Integration**.
   - Search for `Navimow` in HACS and click **Install**.

3. **Home Assistant Configuration:**
   - Restart Home Assistant.
   - Go to Settings -> Devices & Services -> Add Integration -> Search for `Navimow`.
   - Follow the configuration flow to authenticate via OAuth2 using your Navimow account.

The component is installed to the `custom_components/navimow` path in your Home Assistant configuration directory.

## Main Components and Architecture

The integration relies on an external Python SDK (`navimow-sdk`) to interact with the Navimow cloud API and MQTT brokers.

### How the pieces fit together

1. **Authentication (`config_flow.py`, `auth.py`, `const.py`)**: Users authenticate via an OAuth2 flow. `config_flow.py` handles the UI and HA config entry creation. It interacts with the OAuth2 implementation defined in `auth.py` to retrieve access tokens.
2. **Device Discovery & Setup (`__init__.py`)**: Once authenticated, `async_setup_entry` initializes the `MowerAPI` (from `navimow-sdk`) to fetch user devices and MQTT broker credentials via HTTP.
3. **Real-time Communication (`__init__.py`, `coordinator.py`)**: A `NavimowSDK` instance is created to handle the MQTT connection for real-time telemetry. The `NavimowCoordinator` (a `DataUpdateCoordinator`) bridges the MQTT callbacks to Home Assistant's state machine, providing regular state updates and handling HTTP polling as a fallback if the MQTT connection goes stale.
4. **Entities (`lawn_mower.py`, `sensor.py`)**:
   - `lawn_mower.py` exposes a `LawnMowerEntity` that can control the mower (start, pause, resume, dock) by calling HTTP commands via `MowerAPI` and reading state from the `NavimowCoordinator`.
   - `sensor.py` provides read-only sensors, such as the mower's battery percentage.

### Key Dependencies
- Home Assistant `core` components and classes.
- `navimow-sdk>=0.1.2` (External library providing the HTTP API and MQTT client wrapper).

## Directory Map

```text
custom_components/navimow/
├── __init__.py      # Integration setup, OAuth2 initialization, device discovery, and MQTT setup.
├── auth.py          # Custom OAuth2 implementation handling token generation and refresh.
├── config_flow.py   # UI flow for adding the integration and OAuth2 callback handling.
├── const.py         # Constants: URLs, OAuth credentials, default MQTT settings, update intervals.
├── coordinator.py   # DataUpdateCoordinator syncing SDK/MQTT state with Home Assistant entities.
├── lawn_mower.py    # LawnMowerEntity implementation for controlling the mower.
├── manifest.json    # Integration metadata, domain, version, and dependencies.
├── sensor.py        # Sensor entities (e.g., battery).
├── services.py      # Registration of custom Home Assistant services.
├── services.yaml    # Definitions/Schema for custom services.
└── strings.json     # Translations for the config flow and errors.
```

## Open Questions & Security Notes

- **Security Note:** The `CLIENT_SECRET` for OAuth2 authentication is currently hardcoded and committed in the repository inside `custom_components/navimow/const.py`. Committing secrets directly into version control is generally advised against for security reasons.
- **Unclear Component Purpose:** In `custom_components/navimow/services.py`, there is a registered service `set_blade_height`. However, the handler simply raises an error stating that changing the blade height is not supported via the REST API. The actual intended purpose of registering this service when it intentionally errors out is unclear.