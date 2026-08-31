RebootGuard  -  version 260831-1047
==============================================================================

WHAT THIS IS

  Your PC installs updates automatically and restarts to finish them,
  usually overnight. That is fine - unless you left something running.

  RebootGuard lets whoever is at the keyboard postpone that restart for a
  few hours or a few days, without needing admin rights. Holds expire on
  their own, so updates can never be deferred indefinitely by accident.

  Updates still install. Only the restart is postponed.

INSTALLING

  Double-click RebootGuard-Setup.cmd

  It asks for administrator rights, unpacks itself, installs, and cleans
  up. There is nothing to extract first and nothing else to download.

  To see what is inside before running it:

    RebootGuard-Setup.cmd /EXTRACT

  That unpacks the files into a folder beside it and installs nothing.
  It does not ask for administrator rights.

OPTIONS

  Anything the installer accepts can be passed straight through:

    RebootGuard-Setup.cmd -MaxHoldHours 120 -QuickHoldDays 1,3,5
    RebootGuard-Setup.cmd -RebootTime 03:00 -SkipIfUserLoggedOn
    RebootGuard-Setup.cmd -Uninstall

REQUIREMENTS

  Windows 10 or 11, or Windows Server 2016 or newer.
  Windows PowerShell 5.1, which ships with Windows. Nothing to install.
  Administrator rights, to register the scheduled task.

DOCUMENTATION

  USER-GUIDE.html   for the people using the PC - how to postpone a
                    restart, and what the warnings mean.

  It is installed alongside the tool, and the Help button in the window
  opens it. Notes for whoever deploys the tool are installed with it.

IF SOMETHING LOOKS WRONG

  A user says they cannot see the tray icon:
    Windows hides notification-area icons it has not seen before. Look
    behind the "^" arrow next to the clock - it is almost always there.
    Dragging it onto the taskbar makes it stay.

  Anything else - run the health check, which changes nothing:

    powershell -ExecutionPolicy Bypass -File "C:\ProgramData\RebootGuard\Test-RebootGuardInstall.ps1"

    It reports the files, permissions, the scheduled task, what starts at
    logon, the desktop shortcut, and whether the tray is actually running.

SUPPORT

  walter@taucher.llc

------------------------------------------------------------------------------
Coded Cadence Industries  -  Built for the rhythm of work.
Copyright (c) 2026 Walter Taucher LLC   walter@taucher.llc
