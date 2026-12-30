# FileMaker Server Assisted Install Configuration

This repository contains assisted installation configuration files for FileMaker Server across different platforms, along with a unified configuration file that combines all available options.

For detailed information about assisted installation, refer to the official Claris documentation: [Assisted Install of FileMaker Server 17 and later](https://support.claris.com/s/article/Assisted-install-of-FileMaker-Server-17-and-later?language=en_US)

## Files Overview

- `macOS/Assisted Install.txt` - macOS-specific configuration
- `Ubuntu/Assisted Install.txt` - Ubuntu/Linux-specific configuration  
- `Windows/Assisted Install.txt` - Windows-specific configuration
- `unified/Assisted Install.txt` - Unified configuration containing all options, for use on any platform

The files are up to date with FileMaker Server 26.1.1 (December 2026). For what changed, see [Changes since FileMaker Server 22.0.4](#changes-since-filemaker-server-2204).

## File Location Requirements

The Assisted Install.txt file must be placed in the correct location for each platform:

- **Windows**: Assisted Install.txt and Setup.exe must be in the Files folder during installation
- **macOS**: Assisted Install.txt must be in the same folder as the FileMaker Server installer application during installation  
- **Linux**: Assisted Install.txt must be in the same folder as the FileMaker Server DEB installer during installation, and the FM_ASSISTED_INSTALL variable must contain the full path to that folder.

**Note**: The unified file can be used to install on Windows, macOS, and Linux. An option that doesn't apply to a platform is skipped. On Ubuntu, the installer prints "Unknown setting" for each of those options and continues.

### Line endings and encoding

On Ubuntu, the file must be plain text (ASCII or UTF-8 without a byte order mark) with Unix line endings (LF). The Ubuntu installer rejects a file with Windows line endings (CRLF) or in UTF-16 as "not a valid assisted configuration file".

- `unified/Assisted Install.txt` and `Ubuntu/Assisted Install.txt` have Unix line endings. Keep them that way when you edit them on Windows.
- `Windows/Assisted Install.txt` is UTF-16, the same as the file that comes with the Windows installer. Don't use that one on Ubuntu.

### Order of the options

The order matters in two places on Ubuntu:

- `Swap File Size` has to come before `Swappiness`, otherwise `Swappiness` is ignored.
- `License Accepted` has to come before `Deployment Options` when you use `Deployment Options=3`, because the installer stops reading the file at that value.

The files in this repository have the right order.

## Configuration Options

"Default" is the value in the file that comes with FileMaker Server 26.1.1. "Since" is the first version of FileMaker Server that has the option.

### Common Options (All Platforms)

| Option | Default | Description | Since |
|--------|---------|-------------|-------|
| `License Accepted` | 0 | Set to 1 to accept the FileMaker Server license agreement. Required for a silent installation | FMS 18 |
| `Deployment Options` | 0 | What to install: see [Deployment Options](#deployment-options) | 0 and 1: FMS 19.4 or earlier. 2 and 3: FMS 26.0.1 |
| `FileMaker Server User` | 0 | The operating system account that runs FileMaker Server. 0 = the default account, 1 = another account. See [FileMaker Server User](#filemaker-server-user) before you use 1 | Windows, macOS: FMS 19.4 or earlier. Ubuntu: FMS 26.0.1 |
| `Admin Console User` | (empty) | User name for the Admin Console. On Windows and macOS, an empty value becomes `admin` | - |
| `Admin Console Password` | (empty) | Password for the Admin Console | - |
| `Admin Console PIN` | (empty) | Four-digit PIN to reset the Admin Console password from the command line | - |
| `License Certificate Path` | (empty) | Full path to the license certificate file (.fmcert) | - |
| `Remove Sample Database` | 0 | Set to 1 to leave out the sample database | Windows, macOS: FMS 19.4 or earlier. Ubuntu: FMS 19.6 |
| `Remove Desktop Shortcut` | 0 | Set to 1 to leave out the desktop shortcut | Windows, macOS: FMS 19.4 or earlier. Ubuntu: FMS 19.6 |
| `Load Previous Configuration` | 0 | Set to 1 to use the settings that a previous installation left behind | Windows: FMS 2023 (20.1). macOS: FMS 2024 (21.0). Ubuntu: FMS 2024 (21.1) |
| `Filter Databases` | 1 | 1 = users only see the databases that they have access to. 0 = users see all hosted databases | FMS 19.6 |
| `Use HTTPS Tunneling` | 0 | Set to 1 to turn on HTTPS tunneling | Ubuntu: FMS 2024 (21.0). Windows, macOS: FMS 2024 (21.1) |
| `Accessible Keyboard Navigation` | 0 | Set to 1 to turn on Accessible Keyboard Navigation for FileMaker WebDirect. See [Accessible Keyboard Navigation](#accessible-keyboard-navigation) | FMS 26.0.3 |
| `Hide Accessible Keyboard Navigation` | 0 | Set to 1 to hide the Accessible Keyboard Navigation setting in the Admin Console. The setting is then off, also if `Accessible Keyboard Navigation=1` | FMS 26.0.3 |

#### Deployment Options

| Value | What gets installed | Since |
|-------|---------------------|-------|
| 0 | FileMaker Server, on the primary machine | - |
| 1 | A FileMaker WebDirect secondary machine | - |
| 2 | The Claris AI Model Server | FMS 26.0.1 |
| 3 | Only the FileMaker command-line tools | FMS 26.0.1 |

#### FileMaker Server User

The file has no option for the name and password of the other account, so `FileMaker Server User=1` doesn't work for an unattended installation on Ubuntu: the installer asks for the account. On macOS, a silent installation of a primary machine stops with an error. Leave the value at 0 for unattended installations.

#### Accessible Keyboard Navigation

On Ubuntu, the installer sets this option every time, also when you update FileMaker Server. If you turned the setting on in the Admin Console, set `Accessible Keyboard Navigation=1` in the file and use the file for the update too. Otherwise the update turns the setting off.

### Platform-Specific Options

#### Windows Only

| Option | Default | Description | Since |
|--------|---------|-------------|-------|
| `Disable 8dot3 Name Creation` | 1 | 1 = turn off the legacy 8.3 short file names in Windows, for security ([IIS short name vulnerability](https://support.claris.com/s/article/Mitigating-the-IIS-Shortname-Vulnerability-in-FileMaker-Server?language=en_US)). This is a setting of the whole machine. 1 is also used if the option is missing | FMS 22.0.4 and 21.1.7 |

#### macOS and Windows Only

| Option | Default | Description | Since |
|--------|---------|-------------|-------|
| `Organization` | (empty) | Organization name, exactly as on your software download page | - |
| `Launch Deployment Assistant` | 1 | 1 = open the Admin Console after the installation | - |
| `Skip Dialogs` | 0 | Set to 1 to skip the installer's dialogs and use the values in the file | - |

#### Ubuntu/Linux Only

| Option | Default | Description | Since |
|--------|---------|-------------|-------|
| `Security Check` | 1 | 1 = warn about an outdated web server and ask whether to continue. Set to 0 for unattended installations | FMS 22.0.2, 21.1.6 and 20.3.5 |
| `Swap File Size` | (empty) | Size of the swap file to create, for example `2G`. Empty = no swap file is created. Ignored if the machine already has swap space | FMS 2024 (21.0) |
| `Swappiness` | 1 | How readily Linux moves memory to the swap file, from 0 to 200. Only used when the installer creates a swap file. The default was 10 before FMS 26.1.1. See the [Linux kernel documentation](https://docs.kernel.org/admin-guide/sysctl/vm.html#swappiness) | FMS 2024 (21.0) |
| `Preserve Firewall` | 0 | 1 = leave the firewall as it is. 0 = a fresh installation turns on ufw. See [Preserve Firewall](#preserve-firewall) | FMS 26.0.1 |

#### Preserve Firewall

With `Preserve Firewall=0`, or without this option, a fresh installation turns on ufw, Ubuntu's firewall, even if you had turned ufw off. The installer opens the ports for FileMaker Server and the standard SSH port, 22.

- Set the option to 1 if you use another firewall, such as an AWS security group, or if SSH uses another port than 22.
- With `Preserve Firewall=1`, the installer doesn't open any ports. If ufw is already on, open the ports yourself.
- An update that installs the new version over the old one leaves the firewall alone. Removing FileMaker Server first and then installing the new version counts as a fresh installation.
- FMS 2024 and FMS 2025 don't have this option. They turn on ufw also when you update, unless firewalld is running.

## Changes since FileMaker Server 22.0.4

| Version | Change |
|---------|--------|
| 26.0.1 (June 2026) | `Preserve Firewall` is new (Ubuntu) |
| 26.0.1 (June 2026) | `Deployment Options` accepts 2 (Claris AI Model Server) and 3 (command-line tools only) |
| 26.0.1 (June 2026) | `FileMaker Server User` also works on Ubuntu |
| 26.0.3 (September 2026) | `Accessible Keyboard Navigation` and `Hide Accessible Keyboard Navigation` are new (all platforms) |
| 26.1.1 (December 2026) | The default for `Swappiness` is 1 instead of 10 (Ubuntu) |

### Options That Are Missing From the Installer

The installer has no dialog, checkbox, or question for these options. The Assisted Install file is the only way to set them during the installation. If you install or upgrade interactively without an Assisted Install file, you get the installer's default.

For some of the options, FileMaker Server has a setting that you can change after the installation. The last three columns show whether you can do that in the Admin Console, with the `fmsadmin` command line interface (CLI), or through the Admin API.

| Option | Platform | Without the file | Admin Console | CLI | Admin API |
|--------|----------|------------------|---------------|-----|-----------|
| `Preserve Firewall` | Ubuntu | A new installation turns on ufw. The installer only asks first if firewalld is running | No | No | No |
| `Accessible Keyboard Navigation` | All | Off | **Yes** | No | No |
| `Hide Accessible Keyboard Navigation` | All | The setting is visible in the Admin Console | No | No | No |
| `Filter Databases` | All | On | **Yes** | No | **Yes** |
| `Use HTTPS Tunneling` | All | Off | **Yes** | **Yes** | **Yes** |
| `Remove Sample Database` | All | A new installation has the sample database | **Yes** | **Yes** | **Yes** |
| `Remove Desktop Shortcut` | All | A new installation adds the shortcut | No | No | No |
| `Disable 8dot3 Name Creation` | Windows | 8.3 short names are turned off | No | No | No |
| `Swap File Size` | Ubuntu | The installer asks whether to create a swap file, and picks the size itself | No | No | No |
| `Swappiness` | Ubuntu | 1 | No | No | No |
| `Security Check` | Ubuntu | The installer asks whether to continue when it finds an outdated web server | No | No | No |

You can use the CLI and the Admin API in a script, to change these settings right after the installation:

- **Database filter**: use the Admin API call `/fmclients/databasevisibility`. The CLI has no command for the database filter.
- **HTTPS tunneling**: use the Admin API call `/fmclients/httpstunneling`, or `fmsadmin set serverprefs EnableHttpProtocolNetwork=true`. With both, restart FileMaker Server afterwards. The Claris documentation doesn't mention this CLI preference, so test the command before you rely on it.
- **Sample database**: close the file, then remove it with `fmsadmin remove`, through the Admin API, or in the Admin Console. FileMaker Server moves the file to the `Removed_by_FMS` folder, so the file stays on the disk until you delete it yourself.

You can only change Accessible Keyboard Navigation in the Admin Console, not in a script. For the options with **No** in all three columns, FileMaker Server has no setting that you can change afterwards. The firewall, the 8.3 short names, the swap file, and the swappiness are settings of the operating system, so change them there.

### What an Upgrade Does With the File

An upgrade here means installing the new version over the old one. If you remove FileMaker Server first, the next installation counts as a new installation and every option applies.

- **Ubuntu**: `Accessible Keyboard Navigation`, `Hide Accessible Keyboard Navigation`, `Security Check`, and the swap options (if the machine has no swap space) apply. Set `Remove Sample Database=1`, otherwise an upgrade with the file puts back a sample database that you deleted. `Filter Databases`, `Use HTTPS Tunneling`, and the firewall stay as they are.
- **Windows**: `Disable 8dot3 Name Creation`, `Remove Sample Database`, and `Remove Desktop Shortcut` apply. `Filter Databases`, `Use HTTPS Tunneling`, and the keyboard navigation options stay as they are.
- **macOS**: The installer uses the choices saved by the previous installation, not the ones in the file.

Claris doesn't document which options apply during an upgrade, so test an upgrade before you rely on this.

## Usage

### Platform-Specific Installation

Use the appropriate configuration file for your target platform:

- **macOS**: Use `macOS/Assisted Install.txt`
- **Ubuntu/Linux**: Use `Ubuntu/Assisted Install.txt`  
- **Windows**: Use `Windows/Assisted Install.txt`

### Cross-Platform Development

For installations on more than one platform, use `unified/Assisted Install.txt`, which contains all available options. Note that platform-specific options will be ignored on platforms that don't support them.

## Configuration Format

All configuration files follow the same INI-style format:

```ini
[Assisted Install]

License Accepted=1
Organization=Your Company Name
Admin Console User=admin
Admin Console Password=YourSecurePassword
Admin Console PIN=1234
License Certificate Path=C:\Users\username\Downloads\LicenseCert.fmcert
```

### Example File Paths

**License Certificate Path examples:**
- Windows: `C:\Users\username\Downloads\LicenseCert.fmcert`
- macOS: `/Users/username/Downloads/LicenseCert.fmcert`
- Linux: `/home/username/Downloads/LicenseCert.fmcert`

**Swap File Size examples (Linux only):**
- 1GB swap file: `1G`
- 2GB swap file: `2G`
- 4GB swap file: `4G`

### Value Types

- **Boolean values**: `0` (false) or `1` (true)
- **String values**: Any text string (can be empty)
- **Numeric values**: Integer values (e.g., `10` for Swappiness)
- **File sizes**: Use format like `1G`, `2G`, `4G` for swap file sizes

## Notes

- An empty value means that the installer uses its default or asks for the value
- Boolean options use `0` for false and `1` for true
- Platform-specific options are automatically ignored on unsupported platforms
- The unified file serves as a comprehensive reference for all available configuration options

### Important Installation Notes

- **License Certificate**: FileMaker Server uses a license certificate (.fmcert) to set the license key. You receive this via email with a link to your software download page. Keep a copy in a safe place for reinstallation purposes.
- **Silent Installation**: For silent installations, `License Accepted=1` is required. If left at the default `0`, the installation will stop.
- **Organization Name**: When specifying an organization, type the name exactly as it appears on the software download page.
- **Multiple-Machine Deployments**: You need separate Assisted Install.txt files for the primary machine and FileMaker WebDirect secondary machines.
- **Default Swap File Sizes**: Without an Assisted Install file, the Ubuntu installer asks whether to create a swap file and picks 1GB, 2GB, or 4GB depending on the free disk space. With an Assisted Install file, you only get a swap file if you fill in `Swap File Size`.
- **Swappiness Values**: 
  - `0` = Avoid using swap file unless absolutely necessary
  - `100` = Equal cost between swap and filesystem paging (balanced)
  - `200` = Maximum swap usage preference
  - Default is `1` since FileMaker Server 26.1.1, and `10` before that
  - Range is 0-200 (see the [Linux kernel documentation](https://docs.kernel.org/admin-guide/sysctl/vm.html#swappiness))
