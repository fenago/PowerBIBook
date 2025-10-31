# Think Like a Data Modeler: Building Dashboards That Scale

## Introduction: The Moment Everything Clicks

Here's a scenario you'll encounter within your first month of using Power BI professionally: Your manager loves the dashboard you built in Chapter 1. In fact, they love it so much that they now want you to add employee demographics, department budgets, and project assignments—all from different Excel files and databases. You try dragging everything into one massive table, and suddenly your dashboard takes 30 seconds to load and your filters don't work properly.

This is the fork in the road where casual Power BI users get stuck, and professionals level up.

The difference isn't talent or experience—it's understanding **data modeling**. Think of data modeling as the architecture of your dashboard. Just as a house needs a solid foundation before you add rooms and furniture, your dashboard needs a well-structured data model before you add fancy visuals.

Here's what makes this chapter different from most Power BI tutorials: We're not going to teach you theory first and applications later. Instead, we're building a real HR analytics dashboard that tracks headcount, turnover, and departmental costs—the exact type of project that demonstrates business value in interviews. Along the way, you'll learn data modeling principles and DAX formulas, but always in context of solving real problems.

By the end of this chapter, you'll understand why some Power BI professionals command salaries $20,000+ higher than others with the same years of experience. The secret? They build dashboards that scale.

## Why Data Modeling Matters More Than You Think

Let me tell you about Sarah, a financial analyst who took a Power BI course online. She learned to create beautiful charts and slicers, built a portfolio dashboard, and landed interviews. But when interviewers asked, "How would you handle a dataset with 10 million rows across 15 tables?"—she froze. She didn't get the job.

Three months later, after learning data modeling, she confidently explained star schemas and relationship cardinality in her next interview. She got an offer with a $15,000 salary bump.

**What changed?** Sarah learned that Power BI isn't just a visualization tool—it's a data modeling platform with visualization capabilities. The modeling part is what makes everything else work.

### The Three Problems Bad Data Models Create

**Problem 1: Performance Disasters**  
When you dump all your data into one giant table, Power BI has to scan millions of rows every time someone clicks a filter. A well-modeled database with proper relationships? It queries only what's needed, responding in milliseconds instead of seconds.

**Problem 2: Maintenance Nightmares**  
Imagine updating an employee's department in 47 different rows because you stored everything in one table. With proper modeling, you update it once in a dimension table, and all related data automatically reflects the change.

**Problem 3: Wrong Answers**  
This is the scariest one. Without proper relationships, your totals might count the same sale three times, or your averages might include inactive employees. Bad models don't just perform poorly—they lie to you.

```{admonition} Real Talk: The Excel Mindset Trap
:class: warning

If you're coming from Excel, your instinct is to put everything in one table. Excel rewards this—lookup formulas work fine with flat tables. But Power BI is built on a relational database engine that expects **multiple related tables**. Fighting this design is like trying to use a hammer as a screwdriver. It might work, but it'll be painful and inefficient.
```

## Understanding Star Schema: Your Data Model Blueprint

The star schema is the most common data model pattern in Power BI, and for good reason—it's simple, fast, and matches how businesses actually organize information.

### The Anatomy of a Star Schema

Imagine you're looking at your organization from above. In the center, you have **facts**—the things that happen: sales, transactions, employee hires, customer orders. Around the center, you have **dimensions**—the context about those facts: who, what, when, where.

**Fact Tables** contain:
- Measurable events or transactions
- Foreign keys linking to dimension tables
- Numeric values you'll aggregate (sum, count, average)
- Many rows (thousands to millions)

**Dimension Tables** contain:
- Descriptive attributes
- Primary keys
- Relatively few rows (tens to thousands)
- The "labels" for your analysis

Here's why this matters: When someone filters your dashboard by "Marketing Department," Power BI doesn't scan millions of fact rows. It finds "Marketing" in the small dimension table, then uses the relationship to grab only relevant fact rows. It's like using an index in a book instead of reading every page.

### A Real Example: HR Analytics Data Model

Let's build the data model we'll use throughout this chapter. We're creating an HR analytics dashboard that tracks:
- Employee headcount and turnover
- Department costs and budgets
- Salary analysis by role and location

Our star schema will have:
- **Fact Table**: `FactEmployeeHistory` (one row per employee per month)
- **Dimension Tables**: 
  - `DimEmployee` (employee details)
  - `DimDepartment` (department info)
  - `DimDate` (calendar dates)
  - `DimLocation` (office locations)

```{admonition} Why a Date Table?
:class: tip

You might wonder why we need a separate date table when dates already exist in the fact table. Here's why: Power BI's time intelligence functions (year-to-date, previous month, etc.) require a proper date dimension. Plus, you'll want attributes like fiscal year, quarter, and day of week that don't belong in your fact table. Trust me on this one—always create a date table.
```

## Building Your First Multi-Table Model

Let's get hands-on. We're going to build this data model step by step, and I'll explain every decision along the way.

### Step 1: Preparing Your Data Sources

First, download the sample data files for this chapter. In a real project, you'd connect to databases or corporate systems, but we're using Excel files so you can follow along without special access.

You'll have four files:
- `EmployeeHistory.xlsx` - Monthly snapshots of all employees
- `Employees.xlsx` - Current employee details
- `Departments.xlsx` - Department information
- `Locations.xlsx` - Office locations

**Open Power BI Desktop** and let's load these files:

1. Click **Get Data** > **Excel Workbook**
2. Navigate to `EmployeeHistory.xlsx`
3. Check the box next to the table name
4. Click **Transform Data** (not Load—we need to clean first)

This opens Power Query, Power BI's data preparation tool.

### Step 2: Cleaning the Fact Table

You're now in Power Query Editor, looking at your employee history data. This is where professionals separate themselves from beginners—they clean data before modeling it.

**Essential cleaning steps:**

```{code-block} powerquery
:caption: Removing unnecessary columns in Power Query

// Remove columns you don't need for analysis
// In the ribbon: Home > Remove Columns > Choose Columns
// Keep only: EmployeeID, Date, DepartmentID, LocationID, Salary, Status

// Ensure proper data types
// Right-click each column header > Change Type
// EmployeeID: Whole Number
// Date: Date
// DepartmentID: Whole Number  
// LocationID: Whole Number
// Salary: Decimal Number
// Status: Text
```

**Why this matters:** Every column you keep uses memory. A dashboard with 50 columns when you only need 10 will be 5x slower. In real projects with millions of rows, this difference is dramatic.

Now rename this query to `FactEmployeeHistory` (double-click the query name in the left pane). Using clear naming conventions is a professional habit that makes your work maintainable.

```{admonition} Power Query vs. DAX: When to Use Which
:class: note

**Use Power Query for:**
- Removing columns
- Filtering rows
- Changing data types
- Merging/appending tables
- Creating new columns from existing data

**Use DAX for:**
- Calculations that need to respond to filters
- Aggregations (sums, averages, counts)
- Time intelligence (YTD, previous month)
- Measures that change based on user selections

Rule of thumb: If it can be done in Power Query, do it there. Power Query happens once at refresh; DAX calculations happen every time someone interacts with your dashboard.
```

### Step 3: Creating Dimension Tables

Now let's load the dimension tables. Click **Get Data** > **Excel Workbook** again and load `Employees.xlsx`. Transform the data:

```{code-block} powerquery
:caption: Preparing the Employee dimension table

// Keep columns: EmployeeID, FirstName, LastName, JobTitle, HireDate, TerminationDate
// Ensure EmployeeID is Whole Number
// Ensure dates are Date type

// Add a full name column for easier reporting
// Add Column > Custom Column
// Name: FullName
// Formula: [FirstName] & " " & [LastName]
```

Rename this query to `DimEmployee`.

**Repeat for the other dimension tables:**
- Load `Departments.xlsx` → Rename to `DimDepartment`
- Load `Locations.xlsx` → Rename to `DimLocation`

When you're done, click **Close & Apply** in the top-left corner. Power BI will load all your tables into the data model.

### Step 4: Creating a Date Table (The Professional Way)

Here's where things get interesting. We're going to create a date table using DAX, not by loading it from a file. This is how professionals do it because it ensures your date table covers all necessary dates and includes all the attributes you need.

In Power BI Desktop:
1. Click **Table tools** > **New Table**
2. Enter this DAX formula:

```{code-block} dax
:caption: Creating a comprehensive date table

DimDate = 
ADDCOLUMNS(
    CALENDAR(DATE(2020, 1, 1), DATE(2025, 12, 31)),
    "Year", YEAR([Date]),
    "Quarter", "Q" & QUARTER([Date]),
    "Month", FORMAT([Date], "MMMM"),
    "MonthNumber", MONTH([Date]),
    "Day", DAY([Date]),
    "DayOfWeek", FORMAT([Date], "dddd"),
    "DayOfWeekNumber", WEEKDAY([Date]),
    "YearMonth", FORMAT([Date], "YYYY-MM"),
    "YearQuarter", YEAR([Date]) & " Q" & QUARTER([Date])
)
```

Let me break down what this formula does:

- `CALENDAR()` creates a table with one row per date between the start and end dates
- `ADDCOLUMNS()` adds calculated columns to that table
- `FORMAT()` converts dates to text in specific formats
- `YEAR()`, `MONTH()`, etc. extract date parts

**Why these specific columns?** Each one serves a purpose:
- `Year`, `Quarter`, `Month` → For time-based filtering
- `MonthNumber` → For sorting months chronologically (not alphabetically)
- `YearMonth` → For trend charts
- `DayOfWeek` → For analyzing patterns by day

```{admonition} Pro Tip: Mark as Date Table
:class: tip

After creating your date table, right-click it in the Fields pane and select **Mark as Date Table**. Choose the `Date` column as your date column. This tells Power BI to use this table for time intelligence functions and enables special date filtering features.
```

### Step 5: Creating Relationships

Now comes the magic moment where we connect everything together. Click the **Model** view icon on the left sidebar (it looks like three connected boxes).

You'll see all your tables laid out. Power BI might have auto-detected some relationships, but we'll verify and create them properly.

**Relationship 1: Fact to Employee Dimension**
- Drag the `EmployeeID` field from `FactEmployeeHistory` 
- Drop it on the `EmployeeID` field in `DimEmployee`
- A line appears connecting them

Click on that line to see the relationship properties:
- **Cardinality**: Many to One (*:1)
- **Cross filter direction**: Single
- **Make this relationship active**: Checked

**What does this mean?**
- *Many to One*: Many fact rows can relate to one employee (because we have monthly history)
- *Single direction*: Filters flow from dimension to fact (filtering employees filters the fact table)
- *Active*: This relationship is used by default in calculations

```{admonition} Understanding Cardinality
:class: note

Cardinality defines how rows in one table relate to rows in another:

**One to Many (1:*)**: One dimension row relates to many fact rows  
*Example: One employee has many monthly history records*

**Many to One (*:1)**: Same as above, just viewed from the other direction  
*Example: Many history records relate to one employee*

**One to One (1:1)**: Each row in one table matches exactly one row in another  
*Rare in star schemas, usually means you should combine the tables*

**Many to Many (*:*)**: Multiple rows in each table can relate to multiple rows in the other  
*Avoid these—they're usually a sign of poor modeling*
```

**Create the remaining relationships:**
- `FactEmployeeHistory[DepartmentID]` → `DimDepartment[DepartmentID]`
- `FactEmployeeHistory[LocationID]` → `DimLocation[LocationID]`
- `FactEmployeeHistory[Date]` → `DimDate[Date]`

All should be Many to One (*:1) with Single cross filter direction.

**Arrange your tables** so the fact table is in the center with dimension tables around it—this visual layout helps you (and others) understand the model at a glance.

Your data model is now complete! This structure will handle millions of rows efficiently and make your DAX calculations much simpler.

## DAX Fundamentals: Excel Formulas' Powerful Cousin

If you're comfortable with Excel formulas, you already have 80% of the mindset needed for DAX. The syntax is similar, but DAX has superpowers Excel doesn't: it understands relationships, responds to filters, and performs calculations across entire tables instantly.

### The DAX Mindset: Measures vs. Columns

This is the #1 concept that trips up beginners: **When should you create a calculated column vs. a measure?**

**Calculated Columns:**
- Created in the data model (Model view or Data view)
- Computed once when data refreshes
- Stored in memory
- Use when: You need a value for each row that doesn't change based on filters

**Measures:**
- Created for calculations
- Computed dynamically based on filter context
- Not stored (calculated on-the-fly)
- Use when: You need aggregations that respond to slicers and filters

**Example:** 
- Calculated Column: Employee's age (based on birthdate)
- Measure: Average employee age (changes when you filter by department)

```{admonition} Rule of Thumb
:class: tip

95% of the time, you want a **measure**, not a calculated column. Measures are more flexible, use less memory, and respond to user interactions. Only create calculated columns when you need row-level values that don't aggregate.
```

### Your First 10 Essential DAX Measures

Let's create the measures that will power our HR analytics dashboard. I'll explain each one in detail, showing you patterns you'll use constantly.

**Switch to Report view**, then click on any table in the Fields pane. Click **New Measure** in the ribbon.

#### Measure 1: Total Employees

```{code-block} dax
:caption: Counting distinct employees

Total Employees = DISTINCTCOUNT(FactEmployeeHistory[EmployeeID])
```

**Why DISTINCTCOUNT instead of COUNT?** 
Because our fact table has one row per employee per month. If we used `COUNT()`, an employee who worked for 6 months would be counted 6 times. `DISTINCTCOUNT()` counts each employee only once, no matter how many rows they have.

**When you'd use this:** Headcount reports, employee demographics, any time you need to know "how many people."

#### Measure 2: Total Salary Cost

```{code-block} dax
:caption: Summing salary across filtered employees

Total Salary Cost = SUM(FactEmployeeHistory[Salary])
```

This is straightforward—add up all salaries in the filtered context. The magic is that this number automatically adjusts when users filter by department, location, or date.

**Pro tip:** Format this as currency. Select the measure in the Fields pane, then in the Measure tools ribbon, set **Format** to "Currency" and choose your currency symbol.

#### Measure 3: Average Salary

```{code-block} dax
:caption: Calculating average salary correctly

Average Salary = 
DIVIDE(
    SUM(FactEmployeeHistory[Salary]),
    DISTINCTCOUNT(FactEmployeeHistory[EmployeeID])
)
```

**Wait, why not just use AVERAGE()?** 

Great question! `AVERAGE()` would average all rows in the fact table. If one employee has 12 monthly records and another has 1, the first employee's salary would count 12 times in the average. Our formula divides total salary by distinct employees, giving each person equal weight.

**The DIVIDE() function** is safer than using `/` because it handles division by zero gracefully, returning blank instead of an error.

#### Measure 4: Active Employees

```{code-block} dax
:caption: Filtering to count only active employees

Active Employees = 
CALCULATE(
    DISTINCTCOUNT(FactEmployeeHistory[EmployeeID]),
    FactEmployeeHistory[Status] = "Active"
)
```

Now we're getting to the good stuff. `CALCULATE()` is the most important DAX function you'll learn. It modifies the filter context before performing a calculation.

**Breaking it down:**
1. Take the distinct count of employees (the first argument)
2. But only for rows where Status = "Active" (the filter argument)

You can add multiple filter arguments separated by commas. `CALCULATE()` is how you answer questions like "What were sales in Q4?" or "How many employees in Marketing?"

```{admonition} CALCULATE: Your DAX Superpower
:class: important

`CALCULATE()` is used in roughly 70% of professional DAX measures. Master this function and you're halfway to DAX proficiency. The pattern is always:

```dax
CALCULATE(
    <what to calculate>,
    <filter 1>,
    <filter 2>,
    ...
)
```

The filters can be:
- Simple: `Table[Column] = "Value"`
- Complex: `Table[Column] > 100 && Table[Column] < 200`
- From other tables: `FILTER(Table, condition)`
```

#### Measure 5: Terminated Employees

```{code-block} dax
:caption: Counting employees who left

Terminated Employees = 
CALCULATE(
    DISTINCTCOUNT(FactEmployeeHistory[EmployeeID]),
    FactEmployeeHistory[Status] = "Terminated"
)
```

Same pattern as Active Employees, different filter. See how reusable these patterns are?

#### Measure 6: Turnover Rate

```{code-block} dax
:caption: Calculating percentage turnover

Turnover Rate = 
DIVIDE(
    [Terminated Employees],
    [Total Employees]
)
```

**Notice something cool?** We're using measures inside other measures! This is called measure composition, and it's a best practice. Instead of repeating the same calculation logic, we reference existing measures.

**Benefits:**
- If you need to change how you count terminated employees, you change it once
- Your formulas stay readable
- You avoid errors from inconsistent calculations

Format this as a percentage: Select the measure, set Format to "Percentage" with 1 decimal place.

#### Measure 7: Previous Month Employees (Time Intelligence)

```{code-block} dax
:caption: Using time intelligence to compare periods

Previous Month Employees = 
CALCULATE(
    [Total Employees],
    DATEADD(DimDate[Date], -1, MONTH)
)
```

Welcome to **time intelligence**—DAX's ability to shift time periods for comparisons.

`DATEADD()` shifts the date filter by a specified number of time periods:
- -1, MONTH = one month back
- -1, YEAR = one year back  
- 1, QUARTER = one quarter forward

This measure shows employee count from the previous month, enabling month-over-month comparisons.

**Critical requirement:** Time intelligence only works if you have a proper date table marked as a date table (which we created earlier).

#### Measure 8: Month-over-Month Change

```{code-block} dax
:caption: Calculating the change from previous month

MoM Employee Change = 
[Total Employees] - [Previous Month Employees]
```

Simple subtraction, but powerful when visualized. This shows headcount growth or decline.

#### Measure 9: Year-to-Date Salary Cost

```{code-block} dax
:caption: Calculating YTD with time intelligence

YTD Salary Cost = 
TOTALYTD(
    SUM(FactEmployeeHistory[Salary]),
    DimDate[Date]
)
```

`TOTALYTD()` automatically calculates from January 1st to the latest date in the current filter context. It's perfect for cumulative metrics.

**How it works:** If you're looking at June, it sums January through June. If you filter to Q3, it sums January through the end of Q3.

#### Measure 10: Average Tenure (Advanced)

```{code-block} dax
:caption: Calculating average employee tenure in months

Average Tenure Months = 
AVERAGEX(
    VALUES(FactEmployeeHistory[EmployeeID]),
    CALCULATE(
        COUNTROWS(FactEmployeeHistory)
    )
)
```

This one's more complex, so let's break it down:

`AVERAGEX()` iterates over a table and averages a calculation for each row:
1. `VALUES(FactEmployeeHistory[EmployeeID])` creates a table of distinct employees in the current filter
2. For each employee, `COUNTROWS()` counts their history records (months employed)
3. `AVERAGEX()` averages these counts across all employees

**The X functions** (`AVERAGEX`, `SUMX`, `COUNTX`) are iterator functions—they loop through rows and perform calculations. They're more flexible than simple aggregation functions but also more resource-intensive.

```{dropdown} Exercise: Create Your Own Measure
:color: info
:icon: pencil

**Challenge:** Create a measure called "Salary Budget Variance" that calculates the difference between actual total salary cost and a budgeted amount of $5,000,000.

**Hints:**
- You'll need to subtract a fixed number from a measure
- Use the `[Total Salary Cost]` measure we already created
- Format the result as currency

**Solution:**
```dax
Salary Budget Variance = 
[Total Salary Cost] - 5000000
```

To make it more dynamic, you could store the budget in a separate table and reference it:
```dax
Salary Budget Variance = 
[Total Salary Cost] - SUM(BudgetTable[BudgetAmount])
```
```

## Building the HR Analytics Dashboard

Now let's put everything together into a professional dashboard. We'll create three pages:
1. **Overview**: High-level metrics and trends
2. **Department Analysis**: Drill-down by department
3. **Employee Details**: Drill-through to individual employees

### Page 1: Overview Dashboard

**Create a new report page** and rename it "Overview" (right-click the page tab).

**Add a card visual for Total Employees:**
1. Click the **Card** visual icon
2. Drag `[Total Employees]` measure to the visual
3. Format: Make the font larger, add a title "Current Headcount"

**Add cards for:**
- Active Employees
- Turnover Rate
- YTD Salary Cost

Arrange these cards across the top of your page—they're your KPIs (Key Performance Indicators).

**Add a line chart for headcount trend:**
1. Insert a **Line chart**
2. X-axis: `DimDate[YearMonth]`
3. Y-axis: `[Total Employees]`
4. Add `[Previous Month Employees]` to create a comparison line

**Add a column chart for salary by department:**
1. Insert a **Clustered column chart**
2. X-axis: `DimDepartment[DepartmentName]`
3. Y-axis: `[Total Salary Cost]`

**Add a slicer for date range:**
1. Insert a **Slicer**
2. Field: `DimDate[Date]`
3. Change to **Between** style (Format pane > Slicer settings)

```{admonition} Dashboard Design Principle: F-Pattern Layout
:class: tip

Users scan dashboards in an F-pattern: across the top, down the left side, then across again. Place your most important metrics (KPIs) at the top, primary filters on the left, and detailed visuals in the main area. This natural flow guides users through your insights.
```

### Page 2: Department Analysis

Create a new page and rename it "Department Analysis."

**Add a matrix visual (like a pivot table):**
1. Insert a **Matrix**
2. Rows: `DimDepartment[DepartmentName]`
3. Values: 
   - `[Total Employees]`
   - `[Average Salary]`
   - `[Turnover Rate]`

**Add conditional formatting:**
- Select the matrix
- Click the dropdown on `[Turnover Rate]` in the Values well
- Choose **Conditional formatting** > **Background color**
- Set high turnover (>15%) to red, low (<5%) to green

**Add a scatter chart for department comparison:**
1. Insert a **Scatter chart**
2. X-axis: `[Average Salary]`
3. Y-axis: `[Turnover Rate]`
4. Values: `DimDepartment[DepartmentName]`
5. Size: `[Total Employees]`

This visualization reveals patterns: Do higher-paid departments have lower turnover? Are small departments more volatile?

### Page 3: Employee Details with Drill-Through

Drill-through pages let users right-click on an employee and jump to detailed information. This is a professional feature that impresses stakeholders.

**Create a new page** and rename it "Employee Details."

**Set up drill-through:**
1. In the **Visualizations** pane, find the **Drill through** well
2. Drag `DimEmployee[FullName]` into it

**Add a card showing the employee's name:**
- Use a text box or card with `DimEmployee[FullName]`

**Add employee details:**
- Cards for: Job Title, Hire Date, Current Salary
- Line chart: Salary history over time
- Table: Monthly employment history

**Test the drill-through:**
1. Go back to the Overview page
2. Right-click on any data point
3. Select **Drill through** > **Employee Details**

You'll jump to the details page filtered to that specific employee. There's a back arrow to return.

```{admonition} Bookmarks: Creating Guided Stories
:class: note

**Bookmarks** capture the state of a page (filters, visuals, selections) so you can create button-driven navigation or tell a story with your data.

**To create a bookmark:**
1. Set up your page exactly how you want it
2. View tab > Bookmarks pane > Add
3. Name it descriptively

**Use cases:**
- Toggle between different views of the same page
- Create a "Reset filters" button
- Build a guided tour of insights

Combine bookmarks with buttons (Insert > Buttons) to create interactive experiences without users needing to know how to filter.
```

## Performance Optimization: Making Your Dashboard Lightning Fast

You've built a sophisticated dashboard, but will it perform well with real-world data volumes? Let's discuss optimization techniques that separate amateur dashboards from professional ones.

### Optimization Technique 1: Reduce Cardinality

**Cardinality** = the number of unique values in a column. High cardinality columns (like transaction IDs with millions of unique values) consume more memory and slow down filtering.

**What to do:**
- Remove high-cardinality columns you don't need for analysis
- If you need them, load them only in dimension tables, not fact tables
- Example: Keep employee names in `DimEmployee`, not in `FactEmployeeHistory`

### Optimization Technique 2: Use Appropriate Data Types

Every column stores data in a specific format. Choosing the wrong type wastes memory.

**Memory consumption by type:**
- Integer (whole numbers): 4 bytes per value
- Decimal: 8 bytes per value
- Text: Variable, but typically 2 bytes per character
- Date: 8 bytes per value

**Best practices:**
- Use Integer instead of Decimal when you don't need decimals
- Use Date instead of DateTime when time isn't needed
- Keep text columns short (truncate long descriptions)

**Example:** Storing employee IDs as text "EMP001" uses more memory than storing them as integers 1, 2, 3. If you need the "EMP" prefix, add it in a calculated column or format it in visuals.

### Optimization Technique 3: Avoid Calculated Columns When Possible

Remember: Calculated columns are computed once and stored in memory. Every calculated column increases your model size.

**Instead of this:**
```dax
// Calculated column in FactEmployeeHistory
FullName = RELATED(DimEmployee[FirstName]) & " " & RELATED(DimEmployee[LastName])
```

**Do this:**
```dax
// Calculated column in DimEmployee only
FullName = [FirstName] & " " & [LastName]
```

The dimension table is much smaller, so the memory impact is minimal.

### Optimization Technique 4: Optimize DAX Measures

Some DAX patterns are faster than others:

**Slow:**
```dax
// Filters the entire fact table row by row
Slow Measure = 
CALCULATE(
    SUM(FactEmployeeHistory[Salary]),
    FILTER(
        FactEmployeeHistory,
        FactEmployeeHistory[Status] = "Active"
    )
)
```

**Fast:**
```dax
// Uses optimized filtering
Fast Measure = 
CALCULATE(
    SUM(FactEmployeeHistory[Salary]),
    FactEmployeeHistory[Status] = "Active"
)
```

The second version lets Power BI's engine optimize the filter. The first version forces row-by-row evaluation.

**Rule:** Use simple filter arguments in `CALCULATE()` whenever possible. Only use `FILTER()` when you need complex conditions.

### Optimization Technique 5: Limit Visual Count Per Page

Every visual on a page sends queries to the data model. A page with 20 visuals sends 20 queries (or more if they interact).

**Best practices:**
- Keep pages to 8-10 visuals maximum
- Use bookmarks to toggle between views instead of cramming everything on one page
- Disable interactions between visuals that don't need to filter each other

**To disable interactions:**
1. Select a visual
2. Format tab > Edit interactions
3. Click the "None" icon above visuals that shouldn't filter when this visual is clicked

```{dropdown} Advanced: Query Diagnostics
:color: primary
:icon: tools

Want to see exactly which queries are slow? Use **Performance Analyzer**:

1. View tab > Performance Analyzer > Start recording
2. Click **Refresh visuals**
3. Stop recording

You'll see how long each visual took to render and can export the DAX queries for analysis. This is invaluable for optimizing complex dashboards.

**What to look for:**
- Queries taking >1 second
- Queries with many `FILTER()` operations
- Visuals that query when they shouldn't (interaction issues)
```

## Common Data Modeling Mistakes (And How to Fix Them)

Let me share the mistakes I see most often when reviewing dashboards, and more importantly, how to avoid them.

### Mistake 1: Bi-Directional Relationships

**The problem:** You created relationships with "Both" cross filter direction because your measures weren't working, and this seemed to fix it.

**Why it's wrong:** Bi-directional relationships can create ambiguous filter paths and make your model unpredictable. They also hurt performance.

**The fix:** 
- Use single-direction relationships (dimension → fact)
- If you need filters to flow both ways, use `CROSSFILTER()` in specific measures:

```dax
Measure with Custom Filter Direction = 
CALCULATE(
    [Your Measure],
    CROSSFILTER(DimEmployee[EmployeeID], FactEmployeeHistory[EmployeeID], Both)
)
```

This gives you bi-directional behavior only where needed, without affecting the entire model.

### Mistake 2: Many-to-Many Relationships

**The problem:** Power BI shows a warning about many-to-many cardinality, but you click