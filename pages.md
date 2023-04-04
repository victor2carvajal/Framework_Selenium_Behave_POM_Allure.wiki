## pages package 

|Description|Example|
|-----------|:-----:|
|Page Object Model (POM) is a design pattern used in software testing that organizes web application testing code into logical and reusable objects. In POM, each page of the application is represented as a separate class, and the page elements, such as buttons, text fields, and links, are defined as member variables of that class. The methods in the class represent the actions that can be performed on the page, such as clicking a button, filling in a form, or verifying the presence of an element. The main goal of POM is to separate the code that interacts with the web application from the test code, making the test code more readable, maintainable, and reusable. By separating the page objects from the test code, developers can easily update the web application without affecting the test code, and vice versa.|classes: product_page.py, cart_page.py home_page.py|

### code 

from selenium.webdriver.support.ui import Select

from selenium.webdriver.common.by import By

from selenium.webdriver.support.wait import WebDriverWait

from selenium.webdriver import ActionChains


class ProductPage:

    orderByDDL = "//select[@id='s-result-sort-select']"

    secondProductBTN = "(//div[@class='a-section aok-relative s-image-fixed-height'])[2]"

    addToCartBTN = "add-to-cart-button"

    cartBTN = "//a[contains(@data-csa-c-type,'button')]"

    def sort_by(self, descending_index):
        Select(self.find_element(By.XPATH, ProductPage.orderByDDL)).select_by_index(descending_index)

    def select_product(self, time):
        WebDriverWait(self, time).until(lambda d: d.find_element(By.XPATH, ProductPage.secondProductBTN))
        self.find_element(By.XPATH, ProductPage.secondProductBTN).click()

    def add_to_cart(self):
        self.find_element(By.ID, ProductPage.addToCartBTN).click()

    def go_to_cart_click_mouse(self, time):
        WebDriverWait(self, time).until(lambda d: d.find_element(By.XPATH, ProductPage.cartBTN))
        act = ActionChains(self)
        act.move_to_element(self.find_element(By.XPATH, ProductPage.cartBTN)).click().perform()


[back to Framework Selenium Python](Framework-Selenium-Python)