### Overview
Vendor category and product information is imported into the EquiX system using normal flat text files.  Two types of files are supported: category and product.  The preferred format for these two files is identical and consists of a simple delimited file (CSV) of 3 columns: product/category unique identifier, property identifier, and property value.

### Property Value Data Types
Only 3 types of property value data are currently supported: string, integer, and decimal.  The integer and decimal types additionally support the specification of a units designator (i.e. inches, pounds, MHz, etc.)

#### String
String data consists of an arbitrary sequence of characters.  Full-text searches are typically applied to this type of data.

#### Integer
Integer data represents whole, non-fractional data.  Integer data can be either positive or negative.  A unit designator can also accompany integer data (i.e. 10", 10ft, 10lb, etc.)  The system automatically recognizes standard unit names and abbreviations.  When searching integer values the system is able to intelligently perform comparisons such as equality, greater than, less than, etc.

#### Decimal
Decimal data represents fractional data where the denominator is expressed as a whole number and the numerator is expressed by figures placed to the right of a decimal point -- i.e. 5.5, 2.35, 3.141592, etc.  Decimal data can be either positive or negative.  A unit designator can also accompany decimal data (i.e. 10.25", 55.25lbs, 3.7GHz, etc.)  The system automatically recognizes standard unit names and abbreviations.  When searching integer values the system is able to intelligently perform comparisons such as equality, greater than, less than, etc.

### Category file
The category file is used to provide category information.  Categories are typically arranged into a parent/child tree structure.  The typical information specified for a category is its name and parent-category.  If a category doesn't have parent category (i.e. it's a 'root' category) then no parent-category property is specified.

#### Example:
The following example consists of 3 categories: 1 root category and 2 child categories of the root.

cat1, name, Root Category
cat2, name, Child 1
cat2, parent, cat1
cat3, name, Child 2
cat3, parent, cat1

##### Alternatively the data can be specified using a more traditional CSV format

cat1, Root Category, 
cat2, Child 1, cat1
cat3, Child 2, cat2


### Products file
The product file is used to provide product information to the EquiX system.  Product information consists of detailed properties or attributes about the product including which category (from the category file) the product belongs to.  Typical properties for a product include name, category, price, width, height, depth, weight, etc.  The properties that make sense for a product vary from category to category.  When providing properties for a product only include the properties that make sense for the product's type.

#### Example:
The following example consists of 2 products: one for each of the child categories from the above example.  Note that the properties specified for the two products are different because they belong to different categories and different properties are required to adequately describe the products.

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