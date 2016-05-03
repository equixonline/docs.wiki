### Overview
Vendor category and product information is imported into the EquiX system using normal flat text files.  Two types of files are supported: category and product.  The preferred format for these two files is identical and consists of a simple delimited file (CSV) of 3 columns each.

### Category File
The category file enables EquiX to map a vendor's category tree structure.  The headers of the file must be "id", "name", and "parent", with the category code, category name and parent category code listed in order.  

If a category doesn't have a parent category (i.e. it's a 'root' category) then no parent-category property is specified.  Each parent and child category must have a unique identifier code to avoid confusion with similar natural names.

#### Category File Example

```
id, name, parent
1000, Shoes,
1010, Sandals, 1000
1020, Sneakers, 1000
2000, Seating,
2010, Bar Stools, 2000
```

### Product File
The product file is used to transmit product catalog details to the EquiX system.  Every product must include the following fields:

* brand, the product's manufacturer
* model, the merchant's model number
* name, the catalog title of the product
* price, excluding sales tax and shipping
* description, the text description of the product.  If possible, please provide product descriptions in HTML.
* units of sale (UOS), expressed as an integer (e.g., the quoted price is per 12 (dozen), or per 1 (each));
* fractional case (FC), a 0/1 flag which indicates whether the item is sold in only whole cases (e.g., only sold by the dozen, so FC = 0) or whether it is sold in "fractional" cases (e.g., will the vendor will break cases and sell 8 out of a case of 12, so FC = 1);
* image, the URL for an image of the product; and
* URL, the URL for the vendor's catalog webpage for the product.

In addition to the above required fields, fields such as "width", "material", "wattage" or any other descriptive information relevant to each product help EquiX to create good product matches.  The more structured the data provided by the vendor, the more accurate the EquiX system can be in matching lost items.  This feature was designed to enable vendors to respond to quote requests faster and more accurately.

#### Product File Example

```
ProductID, Property, Value
KIK-B40, name, Kickers B40 Men's Brown Leather Sandal
KIK-B40, brand, Kickers Shoes
KIK-B40, model, B40
KIK-B40, category, 1010
KIK-B40, price, 47.34
KIK-B40, description, Men's black leather sandal with rubber sole.
KIK-B40, material, leather
KIK-B40, sole material, rubber
KIK-B40, uos, 1
KIK-B40, fc, 0
KIK-B40, url, www.merchant.com/products/product1.html
KIK-B40, image, www.merchant.com/image/product1.jpg
ACM-KL440, name, Acme Seating KL440 Swivel Bar Stool
ACM-KL440, brand, Acme Seating
ACM-KL440, model, KL440
ACM-KL440, category, 2010
ACM-KL440, material, wood
ACM-KL440, seat height, 24"
ACM-KL440, description, Swivel seat with back, wood frame, vinyl seat.  Sold in sets of 4.
ACM-KL440, price, 149.99
ACM-KL440, uos, 4
ACM-KL440, fc, 0
ACM-KL440, url, www.merchant.com/products/product2.html
ACM-KL440, image, www.merchant.com/image/product2.jpg
```

### Property Value Data Types
The EquiX system recognizes data in string, integer/decimal, and Boolean formats.

#### String
String data consists of text data and can contain numbers and letters.

#### Integer/Decimal
Decimal data are strongly preferred to fractions (e.g., 10.5 is better than 10-1/2).  Integers and decimals and can be either positive or negative.  A unit designator can also accompany integer or decimal values (e.g., 8", 55.25 lbs, 3.7GHz, etc.).  EquiX automatically recognizes standard unit names and abbreviations.

#### Boolean
Boolean data can be true/false, 1/0, or yes/no.

### Note on Pricing
Please quote prices in the data file as follows:

* Prices should NOT include sales tax.  EquiX will estimate and add tax based on the location of the loss.
* Prices should NOT include shipping, as that depends on the quantity of products ordered from the vendor.
* Prices MUST NOT BE HIGHER than those quoted on the vendor's website at the time of transmission.  The point of EquiX is to estimate an item's fair market value, and if adjusters and/or claimants find a significantly lower price on the website, it will cause confusion and reduce adjusters' incentive to use EquiX (and forward business to our vendor partners).