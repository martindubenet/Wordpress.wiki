https://wordpress.org/support/article/roles-and-capabilities/

| Capability key | Administrator | Editor | Author | Contributor | Subscriber |
| :--- | :---: | :---: | :---: | :---: | :---: |
| activate_plugins     |✅|❌|❌|❌|❌|
| customize            |✅|❌|❌|❌|❌|
| delete_others_pages  |✅|✅|❌|❌|❌|
| delete_others_posts  |✅|✅|❌|❌|❌|
| delete_pages         |✅|✅|❌|❌|❌|
| delete_posts         |✅|✅|✅|✅|❌|
| delete_private_pages |✅|✅|❌|❌|❌|
| delete_private_posts |✅|✅|❌|❌|❌|
| delete_published_pages |✅|✅|❌|❌|❌|
| delete_published_posts |✅|✅|✅|❌|❌|
| delete_site          |✅|❌|❌|❌|❌|
| edit_dashboard       |✅|❌|❌|❌|❌|
| edit_others_pages    |✅|✅|❌|❌|❌|
| edit_others_posts    |✅|✅|✅|❌|❌|
| edit_pages           |✅|✅|❌|❌|❌|
| edit_posts           |✅|✅|✅|✅|❌|
| edit_private_pages   |✅|✅|❌|❌|❌|
| edit_private_posts   |✅|✅|❌|❌|❌|
| edit_published_pages |✅|✅|❌|❌|❌|
| edit_published_posts |✅|✅|✅|❌|❌|
| edit_theme_options   |✅|❌|❌|❌|❌|
| export               |✅|❌|❌|❌|❌|
| import               |✅|❌|❌|❌|❌|
| list_users           |✅|❌|❌|❌|❌|
| manage_categories    |✅|✅|❌|❌|❌|
| manage_links         |✅|✅|❌|❌|❌|
| manage_options       |✅|❌|❌|❌|❌|
| moderate_comments    |✅|✅|❌|❌|❌|
| promote_users        |✅|❌|❌|❌|❌|
| publish_pages        |✅|✅|❌|❌|❌|
| publish_posts        |✅|✅|✅|❌|❌|
| read                 |✅|✅|✅|✅|✅|
| read_private_pages   |✅|✅|❌|❌|❌|
| read_private_posts   |✅|✅|❌|❌|❌|
| remove_users         |✅|❌|❌|❌|❌|
| switch_themes        |✅|❌|❌|❌|❌|
| upload_files         |✅|✅|✅|❌|❌|

----

| Administrator | Editor | Author | Contributor | Subscriber |
| :--- | :--- | :--- | :--- | :--- |
| activate_plugins<br>customize<br>delete_others_pages<br>delete_others_posts<br>delete_pages<br>delete_posts<br>delete_private_pages<br>delete_private_posts<br>delete_published_pages<br>delete_published_posts<br>delete_site<br>edit_dashboard<br>edit_others_pages<br>edit_others_posts<br>edit_pages<br>edit_posts<br>edit_private_pages<br>edit_private_posts<br>edit_published_pages<br>edit_published_posts<br>edit_theme_options<br>export<br>import<br>list_users<br>manage_categories<br>manage_links<br>manage_options<br>moderate_comments<br>promote_users<br>publish_pages<br>publish_posts<br>read<br>read_private_pages<br>read_private_posts<br>remove_users<br>switch_themes<br>upload_files | delete_others_pages<br>delete_others_posts<br>delete_pages<br>delete_posts<br>delete_private_pages<br>delete_private_posts<br>delete_published_pages<br>delete_published_posts<br>edit_others_pages<br>edit_others_posts<br>edit_pages<br>edit_posts<br>edit_private_pages<br>edit_private_posts<br>edit_published_pages<br>edit_published_posts<br>manage_categories<br>manage_links<br>moderate_comments<br>publish_pages<br>publish_posts<br>read<br>read_private_pages<br>read_private_posts<br>unfiltered_html<br>upload_files | delete_posts<br>delete_published_posts<br>edit_posts<br>edit_published_posts<br>publish_posts<br>read<br>upload_files | delete_posts<br>edit_posts<br>read | read |

## Functions

### Rename an existing role

```
function rename_existing_role() {
    global $wp_roles;

    if ( ! isset( $wp_roles ) )
        $wp_roles = new WP_Roles();

    $wp_roles->roles['contributor']['name'] = __('Sales Clerk', 'MyTheme');
    $wp_roles->role_names['contributor'] = __('Sales Clerk', 'MyTheme');
}
add_action('init', 'rename_existing_role');
```

### Add a custom user role

```
add_role(
	'voluntary_worker',
	__( 'Voluntary Worker', 'MyTheme' ),
	array(
		'read'         => true
	)
);
```