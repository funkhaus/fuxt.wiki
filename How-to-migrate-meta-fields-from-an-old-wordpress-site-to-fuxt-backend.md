In the original WordPress admin inspect the element of the meta field you want to migrate, and copy the name (ex: `_custom_video_url`).

In the new WordPress site create the new acf meta fields you want to migrate content in to.

Inspect the element of the new meta field and copy the `data-key` content (ex: `field_field_60cbeab35135e`).

Update the relevant info in this [gist](https://gist.github.com/drewbaker/6da547718f052fe9447f3cd4c930b09c) and add to `wp-functions.php` in your project's backend.

