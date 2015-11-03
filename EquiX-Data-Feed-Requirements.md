### Overview
Vendor category and product information is imported into the EquiX system using normal flat text files.  Two types of files are supported: category and product.  The preferred format for these two files is identical and consists of a simple delimited file (CSV) of 3 columns: product/category unique identifier, property identifier, and property value.

### Property Value Data Types
4 types of property values are currently supported: string, integer, decimal, and boolean.  The integer and decimal types additionally support the specification of a units designator (i.e. inches, pounds, MHz, etc.)

#### String
String data consists of an arbitrary sequence of characters.  Full-text searches are typically applied to this type of data.

#### Integer
Integer data represents whole, non-fractional data.  Integer data can be either positive or negative.  A unit designator can also accompany integer data (i.e. 10", 10ft, 10lb, etc.)  The system automatically recognizes standard unit names and abbreviations.  When searching integer values the system is able to intelligently perform comparisons such as equality, greater than, less than, etc.

#### Decimal
Decimal data represents fractional data where the denominator is expressed as a whole number and the numerator is expressed by digits placed to the right of a decimal point -- i.e. 5.5, 2.35, 3.141592, etc.  Decimal data can be either positive or negative.  A unit designator can also accompany decimal data (i.e. 10.25", 55.25lbs, 3.7GHz, etc.)  The system automatically recognizes standard unit names and abbreviations.  When searching decimal values the system is able to intelligently perform comparisons such as equality, greater than, less than, etc.

#### Boolean
Boolean data consists of simple true/false, 0/1, yes/no data.

### Category file
The category file is used to provide category information.  Categories are typically arranged into a parent/child tree structure.  The typical information specified for a category is its name and parent-category.  If a category doesn't have a parent category (i.e. it's a 'root' category) then no parent-category property is specified.

Each parent and child category must have a unique identifier code to avoid confusion with similar natural names.

#### Example:
The following example consists of 3 categories: 1 root category and 2 child categories of the root.

```
CategoryID, Field, Value
cat1, name, Root Category
cat2, name, Child 1
cat2, parent, cat1
cat3, name, Child 2
cat3, parent, cat1
```

### Products file
The products file is used to provide product information to the EquiX system.  Product information consists of detailed properties or attributes about the product including which category (from the category file) the product belongs to.  Typical properties for a product include name, category, price, description, width, height, depth, weight, etc.  The properties that make sense for a product vary from category to category.  When providing properties for a product only include the properties that make sense for the product's type.

Please note: the more structured the data provided by the vendor, the more accurate the EquiX system can be in matching lost items.  This feature was designed to enable vendors respond to quote requests faster and more accurately.

#### Product Description property in HTML
The product description is a very important property.  If possible, please provide your product description in HTML (i.e. exact same markup as contained on your web-site)

#### Example:
The following example consists of 2 products: one for each of the child categories from the above categories files example.  Note that the properties specified for the two products are different because they belong to different categories and different properties are required to adequately describe the products.

```
ProductID, Field, Value
product1, name, Gas Range
product1, category, cat1
product1, price, 17.34
product1, btu, 25000
product1, width, 30"
product1, height, 36"
product1, depth, 24"
product2, name, Bar Stool
product2, category, cat2
product2, material, wood
product2, seat height, 24"
product2, description, Swivel seat with back
```

#### Additional Fields Required
In addition to specific properties (e.g., dimensions, power ratings, etc.), every product must include the following fields:

* units of sale (UOS), expressed as an integer (e.g., the quoted price is per 12 (dozen), or per 1 (each));
* fractional case (FC), a 0/1 flag which indicates whether the item is sold in only whole cases (e.g., only sold in whole cases of a dozen, FC = 0) or whether it is sold in "fractional" cases (e.g., will the vendor will break cases and sell 8 out of a case of 12, FC = 1);
* URL for an image of the product; and
* URL for the vendor's catalog webpage for the product.

#### Note on Pricing
Please quote prices in the data file as follows:

* Prices should NOT include sales tax.  EquiX will estimate and add tax based on the location of the loss.
* Prices should NOT include shipping, as that depends on the quantity of products ordered from the vendor.
* Prices MUST NOT BE HIGHER than those quoted on the vendor's website.  The point of EquiX is to estimate an item's fair market value, and if adjusters and/or claimants find a lower price on the website, it will cause confusion and reduce adjusters' incentive to use EquiX (and forward business to our vendor partners).
