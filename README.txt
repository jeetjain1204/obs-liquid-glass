OBS STUDIO TRUE LIQUID GLASS ICON BUILDER
=========================================

This kit compiles the exact Apple Icon Composer asset from OBS Studio PR #14022.
It does not create a PNG or use Finder's custom-icon feature.

SOURCE
------
OBS Studio PR #14022:
https://github.com/obsproject/obs-studio/pull/14022
Pinned source commit:
368a15c2d0812f04e0b744277f332656afca9d97

WHY THE BUILD RUNS ON GITHUB
----------------------------
The icon must be compiled by Apple's Xcode asset build system. This kit uses
GitHub Actions' hosted xcode-27 runner, so Xcode does not need to be installed
on your Mac.

ONE-TIME BUILD SETUP
--------------------
1. Create a new repository on GitHub named obs-liquid-glass-icon-build.
   Public is simplest for GitHub Actions usage; the source and scripts are public.
2. Upload this ZIP file itself to the repository root and commit it.
3. In the repository, choose Add file > Create new file.
4. Name the new file exactly:
      .github/workflows/build-icon.yml
5. Open build-workflow.yml from this kit in TextEdit (plain-text mode), copy
   its entire contents, paste them into the new GitHub file and commit.
6. Open the Actions tab. Enable Actions if GitHub asks.
7. Select "Build OBS Liquid Glass icon" > Run workflow > Run workflow.
8. When the run succeeds, open it and download the artifact named
   obs-liquid-glass-icon.
9. Extract that artifact ZIP. It should contain Assets.car,
   obs-entitlements.plist, install-obs-liquid-glass.sh,
   restore-obs-original.sh and BUILD-INFO.txt.

INSTALL ON YOUR MAC
-------------------
1. Quit OBS completely.
2. Keep the extracted artifact files together in one folder.
3. Open Terminal and change directory to that folder. For example:
      cd ~/Downloads/obs-liquid-glass-icon
4. Run:
      chmod +x install-obs-liquid-glass.sh restore-obs-original.sh
      sudo ./install-obs-liquid-glass.sh "/Applications/OBS.app"
5. Enter your Mac password when sudo asks. The installer makes a full backup
   of the original official OBS app before changing anything.
6. When prompted, type INSTALL.
7. Open OBS from Applications. The native icon is read from Assets.car and
   macOS renders its Default, Dark, Clear and Tinted appearances.

IMPORTANT NOTES
---------------
- This modifies the existing OBS application bundle and invalidates its
  original Developer ID signature. The script re-signs it locally using the
  OBS entitlements from the source repository. This is not an Apple Developer
  ID signature and the modified app is not notarized by Apple.
- macOS may ask you to grant Screen Recording, Microphone or Camera access
  again. Re-enable the permissions in System Settings > Privacy & Security.
- OBS scenes, profiles and recordings are stored outside the app bundle and
  are not changed by this installer.
- An OBS update or reinstall will replace the modified app. Run this build
  and installer again after an update if the official release has not yet
  incorporated PR #14022.
- Do not delete the original backup until you have confirmed OBS launches and
  all required capture/audio permissions work.

ROLL BACK
---------
Use the exact backup path printed by the installer:

  sudo ./restore-obs-original.sh "/Applications/OBS.app" \
    "/Applications/OBS (Original Backup YYYYMMDD-HHMMSS).app"

This restores the untouched, officially signed OBS application.
