# Advice On How To Add An Integration
1. Message user [Cgunter1](https://github.com/Cgunter1) with what integration you want to create. This user will discuss and create the issues for that integration.
2. Create a single branch for that integration. The branch should be named after the aggregate issue for that integration. For directions on [Branch Naming](https://github.com/Hackerstat/website/wiki/Branch-Naming).
3. Any integration should have two **MAIN** API routes: route to add that integration to a HackerStat user's account and another route to retrieve any HackerStat user's integration without being authenticated. The first API route is used in the HackerStat user's settings integration webpage, and the second API route is used on a HackerStat user's profile.
4. Any API route must have validation for query parameters and use the HTTPCode object for any status codes sent back to the client.
5. All API routes must have try-catch statements to make sure no errors go unreported to the client.
6. For the frontend, every integration must have a *SetUp* page in the settings page for adding integrations and an integration card for a HackerStat user's profile page.

For any questions, I recommend looking at the code for integrations to understand the workflow for adding an integrations and displaying it for other users.