# Commit Letters

Type a few words and see them spelled out in contribution graph dots, on one or two lines. Save the result as a PNG, or turn it into real dated commits.

## Use the app

Open https://locutus75.github.io/commit-letters/, or open `index.html` from this repository in a browser. There is nothing to install or build.

- Long text gets smaller letters, then a graph wider than 53 weeks. A wider graph works for a PNG but not for Git.
- Press Enter to choose where the second line starts.
- Click a dot to change its shade.

## Put it on your GitHub profile

You need [Node.js](https://nodejs.org) 18.3 or newer, and Git.

1. In the app, press **Save for Git**. A lower background activity setting means fewer commits.
2. Preview it. This changes nothing:

   ```
   node paint.mjs hello-world.json --year 2025
   ```

3. Create the commits in a new folder:

   ```
   node paint.mjs hello-world.json --year 2025 --write ../hello-world-art
   ```

4. Create an empty GitHub repository, then run the two commands the script prints.

Two lines paint two years: the first line goes in `--year` and the second in the year after. Your profile shows one year at a time.

**Use a separate repository for the commits**, not this one, so that you can remove the drawing by deleting that repository.

GitHub counts the commits only if they use [an email address connected to your account](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/troubleshooting-missing-contributions) and sit on the default branch of a repository that isn't a fork. They can take up to 24 hours to appear. The commits add to your existing activity, so a quiet year gives the clearest letters. If busy days drown them out, raise `--strength`.

## License

See [LICENSE](LICENSE).
