Description of "LODs"
Sum of Sales, sum of Fixed, sum of Exclude and sum of Includes for each Continent broken down by Customer Segment. The data is filtered on Max_Field, which has multiple members selected.
Sum of Sales Properties
Marks

The mark type is Bar (Automatic).
The marks are labeled automatically.
Stacked marks is on.

Shelves

Rows:
Customer Segment, Continent
Columns:
Sales, Fixed, Sum of Exclude, Includes
Filters:
Max_Field

Sum of Fixed Properties
Marks

The mark type is Bar (Automatic).
The marks are labeled automatically.
Stacked marks is on.

Shelves

Rows:
Customer Segment, Continent
Columns:
Sales, Fixed, Sum of Exclude, Includes
Filters:
Max_Field

Sum of Exclude Properties
Marks

The mark type is Bar (Automatic).
The marks are labeled automatically.
Stacked marks is on.

Shelves

Rows:
Customer Segment, Continent
Columns:
Sales, Fixed, Sum of Exclude, Includes
Filters:
Max_Field

Sum of Includes Properties
Marks

The mark type is Bar (Automatic).
The marks are labeled automatically.
Stacked marks is on.

Shelves

Rows:
Customer Segment, Continent
Columns:
Sales, Fixed, Sum of Exclude, Includes
Filters:
Max_Field

Dimensions
Max_Field has 6 members on this sheet
Members: Africa; Asia; Australasia; Europe; North America; ...
The formula is {FIXED [Continent]:MAX([Continent])}
Continent has 6 members on this sheet
Members: Africa; Australasia; Europe; North America; South America; ...
Continent is sorted descending by sum of Sales.
Customer Segment has 4 members on this sheet
Members: Consumer; Corporate; Home Office; Small Business
Measures
Sum of Fixed ranges from 5,910,570 to 11,304,866 on this sheet.
The formula is {FIXED  [Customer Segment]: SUM([Sales])}
Sum of Exclude ranges from 415,111 to 11,303,623 on this sheet.
The formula is {EXCLUDE  [Customer Segment]:SUM([Sales])}
Sum of Includes ranges from 59,627 to 4,333,195 on this sheet.
The formula is {INCLUDE [Customer Segment]:SUM([Sales])}
Sum of Sales ranges from $59,627 to $4,333,195 on this sheet.



