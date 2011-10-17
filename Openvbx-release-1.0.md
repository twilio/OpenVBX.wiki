## OpenVBX 1.0.5

- fixed issue with validation of `rest_access` tokens
- modified Twilio Client interface to request a new `rest_access` token for each call
- fixed iPhone install url helper

## OpenVBX 1.0.4

- changed cookie tracking in dial applet to use the built in CI session instead 
- fixed issue with browser phone when the client connection takes a while to become ready
- fixed online status indicator for new users
- added better messaging during install if server tests do not pass
- added progress indicator in submit button during upgrade
- fix double encoding bug with output sanitization
- fix to properly use `recording_host` if provided
- fix for OpenVBX running on nginx servers
- fix to properly persist session data on twiml delivery
- minor fixes, updates, and JS nicities

## OpenVBX 1.0.3

- Fixed infinite subtenant redirect

## OpenVBX 1.0.2

- Fixed bad behavior if flash is not Installed or if a Flash blocker is in use
- Fixed flow editor & possible flow failure if `date.default_timezone` is not defined in PHP for the timing Applet
- Fixed issue with handling normal numbers in Dial applet
- Allow dismissal of the Browser Phone slider in case of an error

## OpenVBX 1.0.1

- Handling browser not having flash or a using a flash-blocker

## OpenVBX 1.0

- Twilio Client Support
- Site now runs in an iFrame to provide persistent call support to Twilio Client calls
- jQuery 1.6.2 & jQuery UI 1.8.14
  - jQuery 1.6 made some important changes. More information about what changed with jQuery 1.6 can be found here: http://blog.jquery.com/2011/05/03/jquery-16-released/
  - upgraded Soundmanager2 plugin & now require Flash 9
- Added plugin page titles
- Added the ability to rename flows
- Fix incoming numbers query to properly pull all incoming numbers for an account
- Fixed bug in Dial applet that would cause an infinite dial loop
- Fixed bug in Menu applet that would cause it not to save and/or damage data
- Removed iPhone app banner
- Normalized `OpenVBX.home` & `OpenVBX.assets` in site wide JS to NOT have a trailing slash
- Fixed bug that prohibited the use of OpenVBX with database table prefixes
- Many bug fixes
- Updated repository layout to use Git Flow principles
  - learn more about git-flow here: https://github.com/nvie/gitflow

## Known Issues

- Infinite login redirect on some server/browser combinations
- Infinite loop on Group dial on some server setups