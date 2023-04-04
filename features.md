### behave bdd 

|Description|Example|
|-----------|:-----:|
|Behave is a popular Python-based testing framework used for behavior-driven development (BDD) that allows developers to write tests in natural language that can be understood by both technical and non-technical team members. With Behave, the tests are written in Gherkin syntax, which is a simple language that uses keywords such as Given, When, Then, And, and But to describe the behavior of a system.|Feature: add and delete products to the cart|

## code 

Feature: add and delete products to the cart

  Scenario Outline: add and delete products from Amazon page to the cart
    
    Given the user is at "<home_page>"
    When user search a new "<product>"
    And sort by "<index>" order the list
    And add the product
    Then delete de product
    Examples: data
    |product        |index|home_page                   |
    |iphone 14 pro  |  1  |https://www.amazon.com/-/es/|
    |washing machine|  2  |https://www.amazon.com/-/es/|

[back to Framework Selenium Python](Framework-Selenium-Python)