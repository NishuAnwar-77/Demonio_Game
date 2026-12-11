DEMONIO - EMAIL-ONLY REGISTRATION AND WINDOWS EXPORT

1. SUPABASE (one-time setup)
   Open the existing Demonio project. In Authentication configuration, enable
   Allow new users to sign up and Allow anonymous sign-ins. Save changes.
   Do not disable Row Level Security. No new SQL is needed if the previously
   supplied Demonio_Supabase_Setup.sql completed successfully.
   No email confirmation is sent by anonymous sign-in. Existing email provider
   settings can remain unchanged. If CAPTCHA is required, this guest client does
   not implement CAPTCHA; configure a suitable abuse-protection flow before
   making the game public. Do not remove protections on a production service.

2. REGISTRATION
   Enter an email and select Register / Continue. The email is unverified and
   stored in Supabase Auth user metadata (registration_email). It is NOT an
   account credential or the verified Auth email field. A random UUID-backed
   guest identity and a neutral Player-xxxxxxxx leaderboard name are used.
   On the same Windows user profile, re-entering the same email restores the
   saved guest session, provided its refresh token remains valid. Different
   computers or OS profiles cannot recover a guest account by email alone.
   Existing password-based accounts and scores remain in the database, but are
   not automatically transferred; use the prior version to access them.
   Local refresh tokens are stored in user://demonio_guest_sessions_v1.cfg,
   protected only by OS user-folder access, not a credential vault. Do not share
   this file. Anyone using the same OS account with the email may access that
   saved guest profile. Do not delete the file if you want to retain access.
   Offline profiles remain separate from cloud scores.

3. WINDOWS EXE (Godot editor needed only for the first export)
   Open project.godot in the same Godot version that previously ran the game.
   Editor > Manage Export Templates > install matching templates.
   Project > Export > Windows Desktop (preset already configured).
   Choose Export Project, uncheck Export With Debug, then save Demonio.exe in
   a new folder named Demonio_Windows outside the source project.
   Keep Demonio.exe, Demonio.pck and any emitted DLLs together.
   Right-click Demonio.exe > Show more options > Send to > Desktop (create shortcut).
   Double-click the desktop shortcut to run without Godot or VS Code.
   Alternatively, with Godot open and matching templates installed, run the
   included Export-Windows.ps1 from PowerShell (subject to local script policy).
   It exports to a sibling Demonio_Windows folder and creates the desktop link.
   An unsigned export may show a Windows trust warning; do not disable security
   protections. For distribution, sign the executable using a trusted certificate.

4. VALIDATION STATUS
   Source-level changes only; Windows executable not built in this environment.
   Godot parser, actual export, live anonymous sign-in and game testing must be
   verified on the user's PC. Level definitions, controllers and gameplay assets
   were not modified. The public project key, RLS and existing RPCs are retained.
