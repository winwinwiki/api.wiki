Set these environment variables in EC2 server:

`sudo nano /etc/environment`
  * `export JAVA_HOME=/usr/local/jdk-10`
  * `export M2_HOME=/usr/local/apache-maven/apache-maven-3.5.4`
  * `export M2=$M2_HOME/bin`
  * `export MAVEN_OPTS="-Xms256m -Xmx512m"`
  * `export WINWIN_DB_HOST=<enter db host>`
  * `export WINWIN_DB_NAME=<enter db name>`
  * `export WINWIN_DB_USER=<enter db user>`
  * `export WINWIN_DB_PASSWORD=<enter db password>`
  * `export AWS_COGNITO_USER_POOL_ID=<enter user pool id>`
  * `export AWS_COGNITO_CLIENT_ID=<enter client id>`
  * `export AWS_REGION=<enter region>`
  * `export AWS_COGNITO_ENDPOINT=<enter endpoint>`
  * `export AWS_COGNITO_IDENTITY_POOL_ID=<enter identity pool id>`
  * `export AWS_ACCESS_KEY_ID=<enter access key>`
  * `export AWS_SECRET_ACCESS_KEY=<enter secret key>`