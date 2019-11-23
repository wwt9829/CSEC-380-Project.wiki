- **How do you prevent XSS is this step when displaying the username of the user who uploaded the video?**
- **How do you ensure that users can’t delete videos that aren’t their own?**

We perform a two-step check to verify the identity of a user, and the owner of a video, before allowing deletion. The first step is to verify that the session id of a user is a valid session id (thereby verifying authentication). The second step is to verify that the user id of the current user is the user id of the video owner (thereby verifying authorization).
