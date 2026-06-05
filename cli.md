### Menu

```bash
wp menu list
wp menu item list primary
wp menu item update 268 --link='https://omahtrans.id/harga-sewa-mobil-dropoff/'
main wp menu item add-custom primary 'Harga Sewa Mobil Dropoff' 'https://omahtrans.id/harga-sewa-mobil-dropoff/' --parent-id=123


```

### Post

```bash
wp post create file.txt
wp post create --post_type=page \
--post_title='Daftar Harga Sewa Mobil Dropoff' \
--post_status='publish' \
--post_author=1 \
--post_name='harga-sewa-mobil-dropoff' \
 local-dev/database/storage/lorem/1.txt

wp post meta list id
wp post meta add id key value
wp post meta add 269 _wp_page_query dropoff
wp post meta add 269 _wp_page_template daftar-harga.php

```

### Term

```bash
wp term list bus_pariwisata_category
wp term create bus_pariwisata_category Pariwisata
wp term update bus_pariwisata_category Pariwisata

# Create a new category "Apple" with a description.
wp term create category Apple --description="A type of fruit"
Success: Created category 199.

# Change category with id 15 to use the name "Apple"
wp term update category 15 --name=Apple
Success: Term updated.

# Change category with slug apple to use the name "Apple"
wp term update category apple --by=slug --name=Apple
Success: Term updated.
```
