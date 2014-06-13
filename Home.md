## Helpful Snippets

#### Always show children and grandchildren under parent
```php
/**
 * Customize the BE Subpages widget to always show the children and grandchildren
 *
 * @param array $parents
 * @return array
 */
function be_subpages_widget_parents_args( $parents ) {
	$pages =  get_pages( array( 'child_of' => $parents[0] ) );
	foreach ( $pages as $page ) {
		$parents[] = $page->ID;
	} 

	return $parents;
}
add_filter( 'be_subpages_widget_parents', 'be_subpages_widget_parents_args' );
```