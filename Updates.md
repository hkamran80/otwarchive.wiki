Updating the Archive is relatively simple.

1. Pull the latest production tag or commit from otwcode/otwarchive into the main branch.

   > First off, I pulled code from MASTER, which I shouldn't have done. I know that now (thank you, James!) because in reality, I should have only updated from the current level of code running on the OTW's AO3. If you want to know their current code, head over to AO3 and look at the footer. It'll say "otwarchive v" and a number. That's the tag that you need to check out when you're ready. I don't know git all that much - but now I know a hell of a lot more than I did. So checking out the tag for OTW's code will download the current stable version instead of something in MASTER that may not work.
   > 
   > *– [Implementing OTW's Code To Build SquidgeWorld, Chapter 8: Post Install - Fun with Upgrades](https://squidgeworld.org/works/34491/chapters/77523) (squidgie)*

2. Create a branch off the main branch named `otwarchive-{tag}`.

3. Create a pull request from the `otwarchive` branch into `docker-production`.

   Ensure it has the `update` label, then rebase any commits if necessary.

   See [PR #3](https://github.com/hkamran80/otwarchive/pull/3) for an example.

4. Merge the pull request.

5. On the production system, stop the Compose stack and make a backup of the `es`, `db`, and `redis` folders.

6. Pull from the `docker-production` branch and update any necessary configuration.

   For example, with [PR #3](https://github.com/hkamran80/otwarchive/pull/3), the update to Active Storage required disabling some configuration for filesystem-based storage instead of the OTW's preferred S3 storage.

7. Run `docker compose run --rm worker rake db:migrate` and, if needed, relevant `rake After` tasks.

   This can be run against any `web`-based container (`web`, `worker`, or `scheduler`).

   There seems be no configuration for just running `rake After`, so running the relevant tasks requires running them manually, e.g. `docker compose run --rm worker rake After:sortable_tag_names`.

8. Start the Compose stack fully and adjust components to ensure they continue to work as expected.