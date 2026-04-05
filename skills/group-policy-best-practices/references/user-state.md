# User State

## Contents

- [Folder Redirection](#folder-redirection)
- [Roaming profiles](#roaming-profiles)
- [Primary computers](#primary-computers)
- [Preferences and scripts](#preferences-and-scripts)
- [Software deployment](#software-deployment)
- [Desktop, browser, and shell controls](#desktop-browser-and-shell-controls)
- [Rollout checklist](#rollout-checklist)

## Folder Redirection

- Configure Folder Redirection in the dedicated user-side Folder Redirection node, not by ad-hoc scripts when a supported policy exists.
- Redirect only the folders that benefit from central management.
- Use unique per-user target paths.
- The safest default is usually a root path that creates a separate folder for each user.
- Validate share and NTFS permissions before rollout.
- Decide in advance whether support staff need access or whether exclusive user rights are acceptable; Microsoft's default recommendation is to grant the user exclusive rights unless support requirements say otherwise.
- Define policy removal behavior before production rollout.
- Roll out gradually because first-time folder moves can be expensive.

## Roaming profiles

- Deploy Folder Redirection before Roaming User Profiles when both are used, so the profile stays smaller and sign-in remains faster.
- Keep roaming profiles lean.
- Treat AppData, caches, and browser data carefully because they can inflate profile size and logon time.
- Use separate profile versions across different Windows profile versions instead of expecting a supported in-place migration between them.
- If the profile share uses DFS Namespaces or DFS Replication, design so users reach only one authoritative target and do not edit conflicting copies on different servers.
- If the profile share is clustered, disable continuous availability on the share to avoid performance issues.
- Separate profile reset or recovery procedures from normal policy design.
- Avoid combining multiple user-state technologies without clearly defining ownership of each folder or cache path.

## Primary computers

- Designate primary computers before enabling Folder Redirection or Roaming User Profile GPOs when you want data to stay off non-primary devices.
- If you enable primary computer support for Roaming User Profiles, enable it for Folder Redirection as well so documents and other user files stay out of the roaming profile.
- Test both the primary and non-primary experience so support teams know what local versus roaming behavior should look like.

## Preferences and scripts

- Group Policy Preferences process items from top to bottom.
- Be careful with item-level targeting, replace actions, and stop-on-error behavior.
- Do not use Group Policy Preferences items that store passwords with `cpassword`; they are a major security risk and should be removed wherever found.
- Avoid replace-heavy printer mappings and other high-churn preference items unless truly necessary.
- Keep logon and startup scripts short, deterministic, and easy to disable for testing.
- Document support impact for auto-logon, power-plan, or printer preference changes.

## Software deployment

- Use clean, stable UNC paths for software deployment repositories.
- Do not treat Group Policy Software Installation as the first-choice software deployment platform; it is legacy technology and should usually lose to modern tools such as Intune or another current software deployment system.
- Keep package ownership and deployment timing clear.
- Remember that software installation policy is processed at computer startup and user logon, not as an ordinary background refresh action.
- Treat Group Policy Software Installation as a fallback for narrow legacy cases rather than the default answer for modern application deployment.
- Separate packaging, targeting, and rollout decisions instead of hiding everything in one large GPO.
- Pilot deployments before broad rollout.

## Desktop, browser, and shell controls

- Prefer supported Administrative Template settings over scripts or registry hacks.
- Keep wallpaper, browser home page, Control Panel visibility, and shell customization separate from security baselines.
- Treat user-experience policy as a managed service with validation and rollback, not as harmless decoration.

## Rollout checklist

When answering from this file, include:

- where the user-side GPO should be linked
- whether loopback is needed for shared-device scenarios
- how to validate permissions, sync behavior, and user sign-in performance
- how to back out the change safely if data movement or profile behavior is wrong
