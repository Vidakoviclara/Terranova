# US1 – User Login: Planning prompt and plan (Lecture 2)

Team Terranova · GitHub issue #2 · Sprint 1 · Must

## 1. Prompt

```text
I am a student in team "Terranova" at an international Erasmus+ BIP.
We are building a crowdfunding web app where students back projects with
knowledge and time instead of money (based on the course app "SkillPledge").
Tech stack: ASP.NET Core MVC (.NET 10, C#), Entity Framework Core,
SQL Server (LocalDB on the Windows lab computers, Docker on Macs),
ASP.NET Core Identity, Bootstrap 5.

Our first Must story (GitHub issue #2, Sprint 1):
"US1 – User Login: As a registered user, I want to log in to my account,
so that I can manage my projects."

Related stories on our board: US2 Post a Project, US3 Edit My Project,
US4 Delete My Project (all Must, Sprint 1). Only logged-in owners may
edit or delete their own projects.

Do NOT write code yet. Give me a plan only:
1. Write 3–5 acceptance criteria in Given–When–Then format
   (successful login, wrong password, logout, access to a protected page).
2. Explain what ASP.NET Core Identity already provides out of the box
   and what we still have to build or configure.
3. List the steps in order and the files we will most likely touch.
4. Split the work into small tasks (max. 1–2 hours each) that we can put
   on our GitHub Projects board, each with a short title.
5. Name the main risks (e.g. database/migrations, lab computer vs. Mac,
   passwords in GitHub) and how to avoid them.
6. Tell us how to test the story manually before we move it to "Done".

Keep it short and in simple English. Ask me if something is unclear
instead of guessing.
```

## 2. AI plan (result)

**Key finding:** The Sprint 1 template app already contains ASP.NET Core Identity
(register + login, no e-mail confirmation) and demo users from DbSeeder.
US1 is therefore mainly: verify, complete (logout), protect pages and prepare
owner checks for US2–US4. No new login system.

### 2.1 Acceptance criteria (Given–When–Then)
- **AC1 – Successful login:** Given I am a registered user on the login page,
  when I enter my correct e-mail and password, then I am logged in,
  redirected to the projects page, and the menu shows my e-mail and "Logout".
- **AC2 – Wrong password:** Given I am on the login page, when I enter a wrong
  password, then I see an error message, I stay logged out, and the message
  does not reveal whether the e-mail or the password was wrong.
- **AC3 – Logout:** Given I am logged in, when I click "Logout", then I am logged
  out and the menu shows "Login" and "Register" again.
- **AC4 – Protected page:** Given I am not logged in, when I open a page that
  needs a login (e.g. create a project), then I am sent to the login page and,
  after logging in, back to the page I wanted.
- **AC5 – Works everywhere:** Login with a demo user works on the Windows lab
  computer (LocalDB) and on a Mac (Docker).

### 2.2 Identity gives us / we still build
- **Already there:** register and login pages, password hashing, login cookie,
  return-to-page after login (ReturnUrl), lockout after failed attempts.
- **We check or build:** logout link in the menu, `[Authorize]` on the actions
  that need a login, and an owner check (only the owner may edit/delete a
  project, using OwnerId) as preparation for US3/US4.

### 2.3 Steps and files (most likely)
1. Run the app on every computer → `Program.cs`, `appsettings.json`, user secrets (Mac)
2. Test login with a demo user → `Data/DbSeeder.cs`
3. Check the menu (login/logout) → `Views/Shared/_Layout.cshtml`, `_LoginPartial.cshtml`
4. Protect actions → `Controllers/ProjectsController.cs` (`[Authorize]`)
5. Prepare owner check → `ProjectsController.cs` (current user id vs. OwnerId)

### 2.4 Tasks for the board
- T1 Run template app on lab PC and Mac (DB created, migrations applied)
- T2 Test AC1–AC3 with a demo user
- T3 Add/verify Logout in the menu
- T4 Add `[Authorize]` to create/edit/delete actions (AC4)
- T5 Owner check helper for US3/US4
- T6 Manual test on lab PC + update README (where AI helped)

### 2.5 Risks and how we avoid them
- Database does not connect (LocalDB vs. Docker) → Mac: connection string only
  in user secrets, never in `appsettings.json`.
- Migration conflicts → only one person creates migrations per sprint.
- Passwords in GitHub → never commit secrets or real passwords.
- Lockout while testing → many wrong logins lock the account.
- Merge conflicts in `_Layout.cshtml` → one person changes the menu.

### 2.6 Manual test before "Done"
Login with demo user (AC1) → wrong password (AC2) → logout (AC3) → open a
protected page while logged out (AC4) → repeat on lab PC and Mac (AC5).
Only then move US1 to "In review" and open a pull request.