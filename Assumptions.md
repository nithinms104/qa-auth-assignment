# Assumptions

* JWT token is generated after successful login and stored on frontend.
* JWT token is required for accessing protected routes such as Dashboard.
* Token expiration behavior is not specified, assumed token remains valid until logout or expiry configured by backend.
* Email addresses are converted to lowercase before storage.
* Frontend performs basic validation, but backend validation is always enforced.
