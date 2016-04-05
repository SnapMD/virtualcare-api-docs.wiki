## Getting Started with the VirtualCare API

In general, the VirtualCare API is a RESTful system that uses JSON for data transmission. It uses both a set of developer credentials and an access token generated for a user account to operate on data in the system.

### Communicating with the API

When you send requests to the VirtualCare API, you will need to provide your assigned developer ID and API access key to verify your access. These are sent to our API via the headers `X-Developer-Id` and `X-Api-Key`. The values for these are assigned when you sign up for the API program. For most actions, you will also need to send an OAuth 2.0 Bearer token gained by logging in as an authorized user. You can find out how to gain this token in the discussion on our API utility functions.

*Note:* You will be assigned test keys for our "sandbox" environment initially. This environment allows you to experiment and develop your solution against test data. When you are ready, we will certify your implementation and issue production credentials.


### API Reference

While we feel that 90% of our customer's needs will be documented here, we also offer a full [API Reference](https://sandbox.connectedcare.md/api/help) for our clients. Please note that while we can provide support for the "core" API demonstrated here on the wiki, API calls documented in the reference and not here are considered part of our "extended" API, which is supported only on a best-effort basis.
