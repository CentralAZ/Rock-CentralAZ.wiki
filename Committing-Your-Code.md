Your commit messages are the foundation for *release notes* and for the *documentation team*.  You can help by following these guidelines when committing your changes:

1. Write as if the end user admin was reading them:

   BAD
> `+ Added a migration`

   GOOD
> `+ Added new View Serving Teams page to manage serving groups`

2. If your change needs to be in release notes, append an asterisk (*) or plus (+) to the beginning of the message. Example:
> `+ Added vital new instructions for the administrator checklist on the Rock home page.`

3. If your change is of no importance whatsoever, prefix it with a minus (-). Example:
> `- Removed incorrect code comments from the Foo block.`

4. If your change is for a fix, write `(Fixes #000)` at the end. Example:
> `+ Fix communications not being sent problem. (Fixes #375)`

5. If your change needs to be documented in the user or developer docs, use the tag `[doc]` or `[devdoc]` in the message. Examples:
>   `+ [doc] Added a small group locator block for use on a public website to locate groups by address.`
>   `+ [devdoc] block developers should now use the [Description] attribute on all blocks.`