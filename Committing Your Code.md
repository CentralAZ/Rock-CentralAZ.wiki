Your commit messages are the foundation for *release notes* and for the *documentation team*.  You can help by following these guidelines when committing your changes:

1. **Use English** Write as if the end user admin was reading them:

   BAD
> `+ Add a migration`

   GOOD
> `+ Added new View Serving Teams page to manage serving groups.`

2. **Asterisk or Plus** If your change needs to be in release notes, append an asterisk (*) or plus (+) to the beginning of the message. Example:
> `+ Added vital new instructions for the administrator checklist on the Rock home page.`

3. **Minus** If your change is of almost no importance, prefix it with a minus (-). Example:
> `- Removed incorrect code comments from the Foo block.`

4. **(Fixes #000)** [If your change is for a fix](https://help.github.com/articles/closing-issues-via-commit-messages), write `(Fixes #000).` at the end of the sentence. Example:
> `+ Fix communications not being sent problem (Fixes #375).`

5. **[doc] or [devdoc]** If your change needs to be documented in the user or developer docs, use the tag `[doc]` or `[devdoc]` in the message. Examples:
>   `+ [doc] Added a small group locator block for use on a public website to locate groups by address.`
>  
>   `+ [devdoc] block developers should now use the [Description] attribute on all blocks.`

6. **[update-_NAME_]** If your change is for one of the external exe apps, use the `[update-FOO]` syntax so that the PackageBuilder app will know that it needs to inform the user that the _NAME_ app has changed and needs to be updated also.
>   `+ [update-Check Scanner] Check scanner is now 30% more awesome.`

## Be Kind

Be kind to the package builder. [Look at all these edits](http://www.diffnow.com/?report=3hnq9) he had to make during a recent package build.

