### Overview
Vendor category and product information is imported into the EquiX system using normal flat text files.  Two types of files are supported: category and product.  The preferred format for these two files is identical and consists of a simple delimited file (CSV) of 3 columns: product/category unique identifier, property identifier, and property value.

### Property Value Data Types
4 types of property values are currently supported: string, integer, decimal, and boolean.  The integer and decimal types additionally support the specification of a units designator (i.e. inches, pounds, MHz, etc.)

#### String
String data consists of an arbitrary sequence of characters.  Full-text searches are typically applied to this type of data.

#### Integer
Integer data represents whole, non-fractional data.  Integer data can be either positive or negative.  A unit designator can also accompany integer data (i.e. 10", 10 ft, 10 lb, etc.)  The system automatically recognizes standard unit names and abbreviations.

#### Decimal
Decimal data are strongly preferred to fractions, and can be either positive or negative.  A unit designator can also accompany decimal data (i.e. 10.25", 55.25 lbs, 3.7GHz, etc.).

#### Boolean
Boolean data consists of simple true/false, 0/1, yes/no data.

### Category file
The category file enables EquiX to map a vendor's category tree structure.  The typical information specified for a category is its name and parent-category.  If a category doesn't have a parent category (i.e. it's a 'root' category) then no parent-category property is specified.

The headers of the file must be "id", "name", and "parent", with the category code, category name and parent category code listed in order.  Each parent and child category must have a unique identifier code to avoid confusion with similar natural names.

#### Example:

```
id, name, parent
1000, Shoes,
1010, Sandals, 1000
1020, Sneakers, 1000
2000, Seating,
2010, Bar Stools, 2000
```

### Products file
The products file is used to transmit product information to the EquiX system.  Product information consists of detailed properties or attributes about the product including which category (from the category file) the product belongs to.  The properties that make sense for a product vary from category to category.  When providing properties for a product only include the properties that make sense for the product's type.

Please note: the more structured the data provided by the vendor, the more accurate the EquiX system can be in matching lost items.  This feature was designed to enable vendors respond to quote requests faster and more accurately.

#### Product Description property in HTML
The product description is a very important property.  If possible, please provide your product description in HTML (i.e. exact same markup as contained on your web-site)

#### Example:
The following example consists of 2 products: one for each of the child categories from the above categories files example.  Note that the properties specified for the two products are different because they belong to different categories and different properties are required to adequately describe the products.

```
ProductID, Property, Value
product1, name, Kickers B40-2 Men's Brown Leather Sandal
product1, brand, Kickers Shoes
product2, model, B40-2
product1, category, 1010
product1, price, 47.34
product1, description, Men's black leather sandal with rubber sole.
product1, material, leather
product1, sole material, rubber
product1, uos, 1
product1, fc, 0
product1, url, www.merchant.com/products/product1.html
product1, image, www.merchant.com/image/product1.jpg
product2, name, Acme Seating KL440 Swivel Bar Stool
product2, brand, Acme Seating
product2, model, KL440
product2, category, 2010
product2, material, wood
product2, seat height, 24"
product2, description, Swivel seat with back, wood frame, vinyl seat.  Sold in sets of 4.
product1, price, 149.99
product2, uos, 4
product1, fc, 0
product2, url, www.merchant.com/products/product2.html
product2, image, www.merchant.com/image/product2.jpg
```

#### Fields Required
Every product must include the following fields:

* brand, the product's manufacturer
* model, the merchant's model number
* name, the catalog title of the product
* price, excluding sales tax and shipping
* description, the text description of the product
* units of sale (UOS), expressed as an integer (e.g., the quoted price is per 12 (dozen), or per 1 (each));
* fractional case (FC), a 0/1 flag which indicates whether the item is sold in only whole cases (e.g., only sold by the dozen, so FC = 0) or whether it is sold in "fractional" cases (e.g., will the vendor will break cases and sell 8 out of a case of 12, so FC = 1);
* image, the URL for an image of the product; and
* URL, the URL for the vendor's catalog webpage for the product.

In addition to the above required fields, fields such as "width", "material", "wattage" or any other descriptive information relevant to each product are especially useful for EquiX to create good product matches.

#### Note on Pricing
Please quote prices in the data file as follows:

* Prices should NOT include sales tax.  EquiX will estimate and add tax based on the location of the loss.
* Prices should NOT include shipping, as that depends on the quantity of products ordered from the vendor.
* Prices MUST NOT BE HIGHER than those quoted on the vendor's website at the time of transmission.  The point of EquiX is to estimate an item's fair market value, and if adjusters and/or claimants find a significantly lower price on the website, it will cause confusion and reduce adjusters' incentive to use EquiX (and forward business to our vendor partners).