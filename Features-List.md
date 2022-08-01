### MVP
- New users can sign up for an account with first name, last name, email, and password. Sign up form includes data validation to check if email is unique and is password matches.
![Signup](https://user-images.githubusercontent.com/98368183/182084042-eca81dc6-5b01-41ec-b48c-e053f39ce571.png)

- Returning users can login with valid credentials. Login form includes data validation to check email and password match database records.
![Login](https://user-images.githubusercontent.com/98368183/182084065-e17e30d2-a4ba-466a-a114-fa5df7e2dfe1.png)

- Users can logout and will be redirected to landing page if the page requires authentication. 

- Users can create listings, which involves a multi-page form with data validations for name, address, city, state, country, latitude, longitude, description, price, and images.
![H1](https://user-images.githubusercontent.com/98368183/182085080-6c7e9061-e215-40c8-8e6e-afcd0ffa6304.png)
![H2](https://user-images.githubusercontent.com/98368183/182085085-0a805483-bbbb-4b0d-aa73-00974058a630.png)
![H3](https://user-images.githubusercontent.com/98368183/182085088-bc4d48cb-fd44-4f5c-8076-3e644db3233a.png)
![H5](https://user-images.githubusercontent.com/98368183/182085105-59196975-f5e4-4285-b3a1-afce15b6ef20.png)
![H4](https://user-images.githubusercontent.com/98368183/182085098-fc92b285-edef-414f-8283-e467a94a848d.png)

- Users can view their listings and edit their listing using a single form page.
![Edit](https://user-images.githubusercontent.com/98368183/182084774-e10f4d73-c160-4ba8-ae3c-5a337259c478.png)

- Users can also delete their listing. This will trigger a cascade to delete any associated reservations.
![Delete res](https://user-images.githubusercontent.com/98368183/182086260-16559b14-29d2-480d-8372-2856d795424f.png)

- Users can create reservations on listings they do not own. The requested dates are verified in the backend to ensure they do not conflict with existing bookings and fall within a valid date range. Hosts of listings are prohibited from booking their own listings.
![Reserve](https://user-images.githubusercontent.com/98368183/182085997-f67e46db-f1de-45eb-bfa9-e80d622cd7dd.png)

- Users can edit and cancel reservations. Past reservations cannot be modified.
![Edit Res](https://user-images.githubusercontent.com/98368183/182086082-76760cfe-16b3-49d3-863a-0fdb8ef5d87c.png)

