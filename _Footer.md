just like how we sign up on whatsapp do the following:

Implement passwordless auth:
	•	User enters phone number → app sends OTP via SMS.
	•	User inputs OTP → backend verifies and returns an auth token.
	•	The app stores a persistent token and uses it for all requests so the user doesn’t have to sign in again unless they explicitly log out or token is revoked.