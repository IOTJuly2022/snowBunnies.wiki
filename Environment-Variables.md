1. To setup environment variables inside STS go to Run -> Run Configurations

2. From there you should be in the Spring configuration, if not click it.

3. Then click the Environment tab inside the Spring configuration

4. Click "Add", then put "DB_USER" as name and with value "<Your username goes here>"

5. Do the same for "DB_PASS" and "DB_URL"

6. For localhost url, most common will be "jdbc:mysql://localhost:3306/snow_bunnies" or if using derby "jdbc:derby:local;create=true"

Now your secret is safe and secure!