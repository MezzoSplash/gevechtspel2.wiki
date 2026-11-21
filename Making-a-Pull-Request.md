# Making a Pull Request (for artists)

Your work reaches the game through a **pull request** (PR): you put your files on a branch of your
own, GitHub checks them, and a developer merges them into `main`. You never change `main`
directly. No command line needed: everything below uses **GitHub Desktop**.

What goes where (folders, names, the Muzzle marker, sounds) is on [Adding Weapons](Adding-Weapons).

---

## Once: set up

1. **Get access.** Ask a developer to add you as a collaborator with **Write** access
   (repo → *Settings* → *Collaborators*). No access? You can still contribute: see
   [Without write access](#without-write-access) below.
2. **Install [GitHub Desktop](https://desktop.github.com)** and sign in with your GitHub account.
3. **Clone the repo:** *File → Clone repository → MezzoSplash/gevechtspel2*. Pick a folder on your
   PC; that folder is the Godot project.
4. **Install Godot 4.7** (the project uses 4.7.2) and open `project.godot` from that folder.

## Every time: from files to PR

1. **Start from the latest main.** In GitHub Desktop: *Current branch → main*, then
   *Fetch origin* / *Pull origin*.
2. **Make a branch.** *Current branch → New branch*, named after what you're doing:
   `art/revolver`, `art/sniper-sounds`, `art/knife-flash`.
3. **Add your files** to the right folder, for example `assets/weapons/revolver/`.
4. **Open the project in Godot once.** Godot imports your files and creates `.import` and `.uid`
   files next to them. **These belong in your PR**: without them the game can't load your model or
   sounds.
5. **Test it.** Open `tools/weapon_lab.tscn` and press **F6**: shoot, reload, switch. If something
   is wrong with your folder, it shows under ⚠ on the right of the screen. **L** rereads your files
   after you save a change.
6. **Commit.** In GitHub Desktop, look at the changed files on the left:
   - Only keep your own files (your folder, with the `.import` / `.uid` files).
   - **Untick** anything you didn't mean to change. Godot sometimes touches `project.godot` or
     other scenes when you open them.

   Write a short summary ("Revolver: model, muzzle flash, sounds") and click *Commit to art/revolver*.
7. **Publish.** Click *Publish branch*, then *Create Pull Request*. GitHub opens in your browser
   with a checklist already in the description. Tick what applies and fill in **who made it and
   under which licence** (it goes into the credits). A screenshot or short clip helps the review.
8. **Wait for the checks.** After a few minutes the PR shows a green tick or a red cross. Red?
   Open *Details*: the weapon check says in plain words what's wrong (a folder name, a sound
   name, Muzzle at the wrong end). Fix it, commit, push again: the PR updates itself.
9. **Review and merge.** A developer looks at it in the game and merges it. Changes asked? Same
   branch: commit and *Push origin*, the PR follows.

Done? Switch back to `main` and pull, so your next branch starts from the latest version.

---

## Things to watch

- **Don't commit `.godot/`.** It's Godot's cache. `.gitignore` already leaves it out.
- **Keep files small.** GitHub refuses files over 100 MB and the repo has no Git LFS:
  - sounds as `.ogg`, not big `.wav`;
  - textures 2048 px or less;
  - no source files (`.blend`, `.psd`, `.spp`) unless they're asked for.
- **One topic per PR.** A PR per weapon (or per set that belongs together) is easier to review
  than everything at once.
- **Never push to `main`.** Always a branch and a PR.

## Without write access

Anyone can contribute through a fork:

1. Click **Fork** on the [repo page](https://github.com/MezzoSplash/gevechtspel2). You now have
   your own copy.
2. In GitHub Desktop, clone **your fork** and follow the same steps.
3. *Create Pull Request* opens a PR from your fork to `MezzoSplash/gevechtspel2` `main`.

On a first PR from a fork, GitHub waits for a maintainer to click **Approve and run** before the
checks start. That's normal.

## Stuck?

Ask in the PR itself (comment on it) or message a developer. A PR that isn't finished yet can be
opened as a **draft** (*Create draft pull request*), so people can look along early.
