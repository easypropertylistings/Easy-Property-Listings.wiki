#Range slider improvements

_Enhancement in 3.4.44_

[commit](https://github.com/prince5ingh/Easy-Property-Listings/commit/ad79d4f20a18efaa58f02ce7cadb7d2328832155)
default is

`<span class="epl-lf-label-txt"> {range_start} {range_sep} {range_end} </span>`

with place holders for start sep & end but it can be changed using filter

`epl_get_range_slider_label_html`

Example :
```
function my_epl_get_range_slider_label_html( $html ) {

        ob_start(); ?>

        <span class="epl-lf-label-txt"> 
                <span class="epl-lf-label-start">{range_start}</span>
                <span class="epl-lf-label-sep">{range_sep}</span> 
                <span class="epl-lf-label-end">{range_end} </span>
        </span>

        <?php

        return ob_get_clean();
}
add_filter( 'epl_get_range_slider_label_html', 'my_epl_get_range_slider_label_html' );
```