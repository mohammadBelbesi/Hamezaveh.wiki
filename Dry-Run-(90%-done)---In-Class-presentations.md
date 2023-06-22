# Home Page
![scrnli_22_06_2023_15-33-16](https://github.com/mohammadBelbesi/Hamezaveh/assets/127425269/66a86909-3df5-4ecc-ad28-a38c9fabd973)
# About Us
![scrnli_22_06_2023_15-33-46](https://github.com/mohammadBelbesi/Hamezaveh/assets/127425269/52ad6f14-ceac-4d36-9947-81376a343af8)
# Login
![scrnli_22_06_2023_15-35-12](https://github.com/mohammadBelbesi/Hamezaveh/assets/127425269/e39f170a-70ec-42a4-862b-88d0123eeeed)
# Sign In
![scrnli_22_06_2023_15-35-33](https://github.com/mohammadBelbesi/Hamezaveh/assets/127425269/b48e851b-46ca-4e38-8735-02ebd24c0d34)
# Recovering Password
![scrnli_11_06_2023_10-40-13](https://github.com/mohammadBelbesi/productsStore/assets/127425269/815d96de-772d-4c0e-baaf-5ea25ff0c283)
# Shopping Page
![scrnli_11_06_2023_10-40-57](https://github.com/mohammadBelbesi/productsStore/assets/127425269/b1a90499-36d5-40b9-8268-41ada676de78)
# Cart Page
## Regular User
![scrnli_13_06_2023_09-14-34](https://github.com/mohammadBelbesi/Hamezaveh/assets/127425269/e4be3a41-8094-4dfe-bb00-3b7832915903)
## Member User
![scrnli_13_06_2023_09-07-27](https://github.com/mohammadBelbesi/Hamezaveh/assets/127425269/102ba4b8-809e-4362-94a1-04f1e7ba49f5)
# Admin Pages
## Managing Events
![scrnli_11_06_2023_10-54-36](https://github.com/mohammadBelbesi/productsStore/assets/127425269/e76173a7-0a9a-477e-a39c-76802e81468b)
## Managing Products
![scrnli_11_06_2023_11-04-01](https://github.com/mohammadBelbesi/productsStore/assets/127425269/0c05e093-c2ed-4679-a74a-7a8a2d3ecb7c)
## Managing Users
![scrnli_11_06_2023_10-45-29](https://github.com/mohammadBelbesi/productsStore/assets/127425269/c96ba4e2-1a86-4e5b-861f-1846ca57831d)
## Managing Orders
![scrnli_11_06_2023_10-48-35](https://github.com/mohammadBelbesi/productsStore/assets/127425269/6a7a072a-7f8d-4a42-a20b-48fecbb87527)
## Statistic Page
### All Statistic 
![scrnli_11_06_2023_10-53-40](https://github.com/mohammadBelbesi/productsStore/assets/127425269/c1d05142-8580-4f94-9024-5b8689cbe433)
### Specific Event Statistic
![scrnli_11_06_2023_11-33-01](https://github.com/mohammadBelbesi/productsStore/assets/127425269/d93ec000-9914-4595-b1e2-90c035b49d80)

# Risk Assessments
| # | Risk Type | Risk | Severity (1-3) | Probability (1-3) | Response / Prevention program |
|---|-----------|------|----------------|--------------------|------------------------------|
| 1 | Financial | Payment processing transport| 2 | 3 | Implement a secure payment gateway, perform regular testing, and provide customer support to address any payment issues; in our website we will provide only a link for this feature |
| 2 | Data Breach | integration between all pages | 3 | 2 | implement right way of merging each part of the application |

# Tests For Our Web Application
| # | Test Name | Test Description |Pre-Condition | Test Step | Expected Result | Actual Result | Prev Status | Present Status  |
|---|---|------------------|---------------|-----------|-----------------|---------------|------------|------------|
| 1 | Data stability | Every time a page is moved, information is automatically deleted, including the times we refresh a page | The system is functioning properly and is capable of displaying web pages | Record the initial state of the page, including the displayed information.<br> Move the page to a different location within the system.<br> Refresh the page.<br> Verify if the information previously displayed on the page is automatically deleted. | The data must be stored | the data has been deleted | Failed | Passed- using redux store |
| 2 | Date Search Validation | Error message is displayed when entering a date in the wrong label | The system is functioning properly and the search module is active | Enter a valid date in the search label instead of the date label.<br> Click on the search button.<br> Verify if an error message is displayed, indicating that the date was entered in the wrong label | An error message should be displayed, indicating that the date was entered in the wrong label | An error message is displayed, indicating that the date was entered incorrectly | Failed | Passed - error message shown |




