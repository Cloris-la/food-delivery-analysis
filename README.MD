#### **Price distribution**
**DAX Implementation:**
```dax
IsFlanders = 
VAR PC = LEFT(FORMAT([postalCode],"0000"),1)
RETURN
    IF(
        PC IN {"2","3","8","9"},
        "YES",
        "NO"
        )

PriceRange = 
SWITCH(
    TRUE(),
    menuItems[price] < 5, "0-5",
    menuItems[price] < 10, "5-10",
    menuItems[price] < 15, "10-15",
    menuItems[price] < 20, "15-20",
    menuItems[price] < 40, "20-40",  
    menuItems[price] < 60, "40-60",
    menuItems[price] < 80, "60-80",
    menuItems[price] < 100, "80-100",
    menuItems[price] < 120, "100-120",
    "120+"
)

![alt text](image.png)
**DAX Implementation:**
```
![alt text](image-1.png)


#### **Distribution of restaurants per city**
![alt text](image-2.png)
![alt text](image-3.png)


#### **Top 10 Pizza Restaurants by Rating**
**DAX Implementation:**
```dax
IsPizza = 
IF(
    SEARCH("pizza",LOWER(restaurants[name]),1,0),
    "Yes",
    "No"
    )

PizzaRanking = 
ADDCOLUMNS(
    FILTER(restaurants, restaurants[IsPizza] = "Yes"),
    "CompositeScore", restaurants[ratings] * 100000 + restaurants[ratingNumber],
    "Rank", RANKX(
        FILTER(restaurants, restaurants[IsPizza] = "Yes"),
        restaurants[ratings] * 100000 + restaurants[ratingNumber],
        ,
        DESC,
        DENSE
    )
)
```

- Created ranking system combining ratings and ratingsNumber volume
- Built interactive bar chart showing top 10 performers

#### **Kapsalon Reataurants Locations & Average Price**
**DAX Implementation:**
```dax
IsKapsalon = 
IF(
    CONTAINSSTRING(LOWER(menuItems[name]
    ), 
    "kapsalon"), 
    "Yes",
     "No"
     )

AvgKapsalonPrice = 
    CALCULATE(
        AVERAGE(menuItems[price]),
        FILTER(
        menuItems,
        menuItems[IsKapsalon] = "Yes" && menuItems[price] > 0
))
```
- Mapped all kapsalon-serving restaurants
- Displayed average pricing by location using geospatial visualization


#### **Best Price-to-Rating Ratio**
**DAX Implementation:**
```dax
PriceToRatingRatio = 
DIVIDE(
    AVERAGE(menuItems[price]),
    AVERAGE(restaurants[ratings]),
    BLANK()
)
```
- Identified restaurants offering best value for money
- Created ranking system for price-performance analysis
![alt text](image-4.png)
![alt text](image-6.png)


#### **Delivery Dead Zones Analysis**
**DAX Implementation:**
```dax
RestaurantDensity = 
CALCULATE(
    COUNT(restaurants[restaurant_id]),
    restaurants[supportsDelivery] = 1
)

DeliveryZoneStatus = 
SWITCH(
    TRUE(),
    [RestaurantDensity] = 0,"Dead Zone",
    [RestaurantDensity] <=  5,"Very low covarage",
    [RestaurantDensity] <= 10,"Low coverage",
    [RestaurantDensity] <= 20,"Medium coverage",
    [RestaurantDensity] <= 50,"Slightly high coverage",
    "High Coverage"
    )
```
- Mapped areas with minimal delivery restaurant coverage
- Categorized zones by delivery service availability
![alt text](image-7.png)
![alt text](image-8.png)


#### **Vegetarian/Vegan Availability Analysis**
**DAX Implementation:**
```dax
IsVegan = 
IF(
    CONTAINSSTRING(LOWER(categories[restaurant_id]),"vegan") ||
    CONTAINSSTRING(LOWER(categories[restaurant_id]),"veggie") ||
    CONTAINSSTRING(LOWER(categories[restaurant_id]),"vegetarian"),
    "Yes",
    "No"
)

VegRestaurantCount = 
CALCULATE(
    DISTINCTCOUNT(restaurants[name]),
    categories[IsVegan] = "Yes"
)
```
- Analyzed vegetarian/vegan restaurant distribution by area
- Created geographic comparison of dietary option availability
![alt text](image-9.png)


#### **World Hummus Order (WHO) - Top 3 Analysis**
**DAX Implementation:**
```dax
IsHummus = 
IF (
   CONTAINSSTRING(LOWER(menuItems[name]),"HUMMUS"),
   "Yes",
   "No"
)

TopHummusRestaurants = 
VAR RankedRestaurants = 
    ADDCOLUMNS(
        FILTER(
            ADDCOLUMNS(
                VALUES(restaurants[name]),
                "City", CALCULATE(MAX(restaurants[city])),
                "Rating", CALCULATE(AVERAGE(restaurants[ratings])),
                "RatingCount", CALCULATE(MAX(restaurants[ratingsNumber])),
                "HummusCount", CALCULATE(COUNT(menuItems[name]), menuItems[IsHummus] = "Yes"),
                "CompositeScore", CALCULATE(AVERAGE(restaurants[ratings])) + 
                                (CALCULATE(MAX(restaurants[ratingsNumber]))/100000)
            ),
            [HummusCount] > 0
        ),
        "Rank", RANKX(
            FILTER(
                ADDCOLUMNS(
                    VALUES(restaurants[name]),
                    "HummusCount", CALCULATE(COUNT(menuItems[name]), menuItems[IsHummus] = "Yes")
                ),
                [HummusCount] > 0
            ),
            CALCULATE(AVERAGE(restaurants[ratings])) + 
            (CALCULATE(MAX(restaurants[ratingsNumber]))/100000),
            ,
            DESC,
            DENSE
        )
    )
RETURN RankedRestaurants

WorldHummusOrder = 
TOPN(3, TopHummusRestaurants, TopHummusRestaurants[Rank], ASC)
```
- Identified top 3 hummus-serving restaurants by rating and review volume
- Created special ranking table with composite scoring system
![alt text](image-10.png)
![alt text](image-11.png)
![alt text](image-12.png)


## Technical Implementation

### **Data Preparation:**
- Connected Power BI to SQLite database using ODBC connector
- Established proper table relationships in data model
- Created calculated columns for categorical analysis (IsPizza, IsKapsalon, IsHummus, IsVegan)

### **DAX Measures:**
- Implemented complex ranking algorithms with tie-breaking logic
- Created composite scoring systems combining ratings and review volume
- Built geographic aggregation measures for location-based analysis

### **Visualizations:**
- **Maps:** Geospatial analysis of restaurant distribution and specialty locations
- **Bar Charts:** Rankings and comparative analysis
- **Tables:** Detailed breakdowns with filtering capabilities
- **Cards:** Key metrics and summary statistics


## Technical Challenges Solved

- **Text vs. Numeric Data Types:** Resolved restaurant_id conversion issues in ranking calculations
- **Ranking Ties:** Implemented composite scoring to eliminate ranking ties
- **Table Relationships:** Properly connected multiple tables with different key structures
- **Geospatial Mapping:** Successfully visualized location-based data with proper aggregation
