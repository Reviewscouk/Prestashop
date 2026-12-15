# Releasing

Owner: Ryan Haddon (@rahaddon). Backup: Ajay Singh (@aj2967).

Customers download this module from the REVIEWS.io dashboard (`dash.reviews.io/platforms/prestashop`). The **Download Plugin** button is a hard-coded link to GitHub's source archive of one tag in this repository:

```
https://github.com/Reviewscouk/Prestashop/archive/refs/tags/<tag>.zip
```

It is set in `apphubdev/reviews-dashboard`, file `resources/views/platforms/prestashop.blade.php` (`$link`). A new tag is not live for customers until that link is changed and the dashboard is deployed.

There are two version numbers:

- The **release tag** (`0.5.8`): the git tag and GitHub Release, and the version in the download link.
- The **module version** (`1.2.7`): `$this->version` in `reviewscouk/reviewscouk.php` and `<version>` in `reviewscouk/config.xml`. PrestaShop shows this one in the store's admin.

Bump both on every release.

## Steps

1. Merge the change to `master` through a pull request. In the same PR, bump the module version in both `reviewscouk/reviewscouk.php` and `reviewscouk/config.xml`, and update `ps_versions_compliancy` if the supported PrestaShop versions changed.
2. Tag the merge commit on `master`. Tags have no `v` prefix:

   ```sh
   git checkout master && git pull
   git tag 0.5.9
   git push origin 0.5.9
   ```

3. Create a GitHub Release from the tag with short release notes.
4. Check the archive builds an installable module:

   ```sh
   curl -sSLo m.zip https://github.com/Reviewscouk/Prestashop/archive/refs/tags/0.5.9.zip
   unzip -q m.zip && cd Prestashop-0.5.9 && bash build.sh   # creates reviewscouk.zip
   ```

   Install `reviewscouk.zip` on a test PrestaShop store and check that the admin shows the new module version.
5. Open a PR in `apphubdev/reviews-dashboard` that changes `$link` in `resources/views/platforms/prestashop.blade.php` to the new tag. Customers get the new version once that PR is merged and deployed.

## Rules

- Only tag commits that are on `master`.
- Never move or delete a tag once it is pushed. The dashboard link and customers' installs point at it. Fix the problem in a new tag instead.
- The dashboard link must always point at a tag, never at a branch (`archive/refs/heads/...`).
- Use semantic versioning for both numbers: bump the patch number for fixes and the minor number for new features.
