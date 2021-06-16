Frequently Asked Questions:

1. Q: Why am I getting a graphql error on a site that was previously working?

   A: This is usually because the site's DNS was updated, which happens when a site goes live. Check in flywheel or with your host to find the updated URL. Usually it looks like `api.website.com/graqhql`.


2.  Q: Why am I getting an error that `$graphql.request is not a function`?

A: This is because the grapqhql client updated the syntax in newer versions.  IN your nuxt config you'll need to update the graphql settings, and update `$graphql.request` to `$graphql.default.request` in your pages.