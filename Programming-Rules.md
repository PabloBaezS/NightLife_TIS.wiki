# 1. Programming Style Guide: 

It is important to follow a consistent coding style to maintain clarity and uniformity across all contributors. Below are the guidelines our team proposes.  

## **Indentation and spacing:**  
Use 4 spaces for indentation, avoid tabs.
## **Naming Convention:** 
Variables and functions should be written in Snake_case and class names should follow PascalCase
## **Comments and Documentation:** 
Inline comments should be used sparingly and only when the code is not self-explanatory.
## **File organization:** 
Keep the structure modular. each app should have its own clear separation of MVT and URL´s.

With these rules we ensure readability and easier collaborations on our Django project.

# 2. Programming rules: 

In order to maintain integrity and standar across the codebase: 

## **Controllers (Views):** 
* Every URL route is associated with a view
* All views should inherit from Django's View class (or subclasses like ListView, DetailView for more specific cases)
* Ensure that every view performs input validation and has proper error handling.

# **Models:** 
* Model classes should be concise and contain only fields and methods directly related to the data structure they represent.
* Always use “charfield” with “choices” for fields that have a fixed set of possible values.

# **Templates:** 
* All templates should extend a base template
* The base template should include reusable blocks such as headers, foots and content for easy modification.
* All templates should use a valid HTML and make use of Django template tags for better separation of logic from presentation.

# **Routes (URL´s):** 
* All URL’s should be names using name parameters for easy reference in template and views.
* URL’s should be well structured and follow RESTful principles (e.g., use /products/ for listing products, /products/<int:id>/ for product details).

By using these style and rule guidelines, you ensure an organized, readable and easy to maintain django project.
