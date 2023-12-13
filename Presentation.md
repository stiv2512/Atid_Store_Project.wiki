## ATID Store Project, QA Course

* **Decomposition of ATID Store with element functions is depicted on a mindmap:**
https://github.com/stiv2512/atidstoreproject/wiki/Mindmap

* **Priority functions that are covered while operation with an app:**
1. Authorization (not operating 'cause web app is a simulator)
1. Choose and buy goods
1. Read/write reviews
1. Goods management in cart 
1. Inner/outer navigation to ‘grab’ users attention (no pages with dead ends)
1. Accessibility tools

* **Main business goals include:**
1. Choosing and selling goods
1. Development of client base, users attention grabbing
1. Colourful and intuitive advertising, brand development
1. Simple navigation
1. Wide options range for precise goods choice
1. ‘Sale!’ strategy and work with coupons  

* **Most crucial test types applied on a product:**
1. Functional testing on integration and system levels
1. Compatibility testing (the more technically adjusted online store is, the higher potential number of customers will be)
1. Security testing because of constant work with colossal amount of sensitive info like credit cards. Customers can pardon seemingly anything but definitely not vulnerability. Once trust is lost, it’s practically impossible to regain it.

* **Brief checklist:**
1. GUI Group - colour palette, font settings, compare elements placement with mockup, inspect all icons, favicon, illustartions, navigate cursor on and click each button and link, tickbox, dropdown lists, radio buttons, sliders. Compare prices on a website and in req-s, insert values from keyboard and files in input fields, check workability of 'Enter' and hotkeys
1. Localization + text proof-reading; languages with different writing directions
1. Module Group (changes within 1 page on client side): perform 'search' function / use filters on a 'Store' page and examine results; manage goods item and namings number within the cart. Equivalence partitioning and boundary value analysis for text fields like 'Search' and in fill-in forms like 'Billing details'
1. Integration - navigation; overall search withing the app; add max number of good namings to cart (use Postman), observe configs of 'Cart' and 'Checkout' pages, operations with Accessibility tools
1. System - sanity, Golden Flow, E2E with changing filter parametres in search, cart management, fill in different field in 'Billing details' and change shipping method on a 'Checkout' page
1. Negative testing is relevant at all functional levels, its ideas have been used in the project and included in test cases
1. Compatibility
1. Authorization checks (theoretical since this module is not functional in ATID Store)
1. Perfomance/load testing (+scalability, failover + recovery)
1. Internet network testing, speed testing, throttling
1. Mobile testing (for web app, not mobile app)

* **Full checklist:**
https://github.com/stiv2512/Atid_Store_Project/wiki/Full-Checklist-(video)

* **Test case examples:**
https://github.com/stiv2512/atidstoreproject/wiki/Test-case-example:-Regression

* **Bug report examples:**
https://github.com/stiv2512/Atid_Store_Project/wiki/Bug-report-examples

* **Test cases for the automation:**
1. Regression testing, most frequently used tests
1. API testing (Postman, easy autotests due to integrated snippets. For example, speed tests – response time is less than x ms). ‘Adding to cart’ function check, any GET requests and JSONs for goods in responses check. Module tests for POST requests where boundary values are checked for input fields, localization testing
1. Some GUI parts with specialized soft
1. Test cases with white-box techniques (security tests, cart counter logic)
1. Use Testim.ai for ‘click’ E2E tests, inner/outer navigation.
1. Crossplatform tests (f. i., in 'Devtools')
1. Performance/load tests
1. Internet connection, throttling, failover/recovery stress tests
1. Mobile tests 

* **Web app additional defects:**
1. Doesn’t have any ‘Help’ and ‘Privacy Policy’ pages, filters for 'Out of stock' and 'Sale!' labels for good pages
1. Maxlength for 'Search' field in 'Header' is not set in HTML code