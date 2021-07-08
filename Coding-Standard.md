## **What is coding standard___**

A coding standard gives a uniform appearance to the codes written by different engineers. It improves readability, and maintainability of the code and it reduces complexity also. It helps in code reuse and helps to detect error easily. It promotes sound programming practices and increases efficiency of the programmers.

## **Purpose of using coding standard___**

1. Increases Efficiency:
It has been observed that software developers spend a significant amount of time in resolving issues that could have been prevented. Establishing coding standards enables the team to detect problems early or prevent them entirely. This enhances the efficiency throughout the software process.

2. Minimize the Risk of Project Failure:
Many a time IT projects fail due to software development problems. Coding standards reduce the risk of failures.

3. Reduces Complexity
Higher the complexity of a code the more vulnerable it is to errors. Coding standards help develop software programs with reduced complexity thereby minimizing errors.

4. Maintenance becomes easy
If a source code is consistent it can be easily maintained. This is because anyone can step in at any stage maintain it or incorporate any modifications.

5. Correction of bugs
A consistent source code makes it easy to locate and correct bugs in the software.


## **Php coding standard___**

1. Indentation  
Your indentation should always reflect logical structure. Use real tabs and not spaces
 
  Example:

  **`[tab]$foo   = 'somevalue';`**
  **`[tab]$foo2  = 'somevalue2';`**



2. Comma after the last array item: this is recommended because it makes it easier to change the order of the array, and makes for cleaner diffs when new items are added.
   
  Example:

  **`$my_array = array(`**
  **`[tab]'foo'   => 'somevalue',`**
  **`[tab]'foo2'  => 'somevalue2',`**
  **`[tab]'foo3'  => 'somevalue3',`**
  **`[tab]'foo34' => 'somevalue3',`**
  **`);`**


3. Opening and Closing PHP Tags: 
When embedding multi-line PHP snippets within an HTML block, the PHP open and close tags must be on a line by themselves.

   (Single Line):	**`<input name="<?php echo esc_attr( $name ); ?>" />`**
    

4. Formatting SQL statements: Always capitalize the SQL parts of the statement like UPDATE or WHERE.
   
   Example:

   UPDATE table_name
   SET column1 = value1, column2 = value2, ...
   WHERE condition;

5. Naming Conventions: 
Use lowercase letters in variable, action/filter, and function names (never camelCase). Separate words via underscores. Don’t abbreviate variable names unnecessarily; let the code be unambiguous and self-documenting.

  Example:

  **`function some_name( $some_variable ) { [...] }`**

6. Constants should be in all upper-case with underscores separating words:

  Example:

  **`define( 'DOING_AJAX', true )`**

7. Files should be named descriptively using lowercase letters. Hyphens should separate words.

  Example:

  **`my-plugin-name.php`**


