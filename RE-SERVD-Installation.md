## How to Install
This page includes all information you need to start developing and contributing to SERVD. This information is also provided in the [README](https://github.com/TCNJSwEngg/servd/blob/master/README.md) located in this repository.

### Postgres: 
1. Install [Postgres](https://www.postgresql.org/download)


### Ruby on Rails: 
1. Install Ruby on Rails using [this tutorial](https://gorails.com/setup/) 


###  GitHub: 
1. Create an account on [GitHub](GitHub.com) 

2. Set up [Git](https://help.github.com/articles/set-up-git/) - While this is not necessary, it allows for easier collaboration!

3. Clone the SERVD repository using the following command:
 
    `git clone https://github.com/TCNJSwEngg/servd.git`


### Run SERVD: 
1. Go to the servd/code directory 

2. Install project dependencies using the following command: 

    `bundle install`

3. Create the databases required for application using the following command: 

    `rake db:create`

4. Perform migration: 

    `rake db:migrate`

5. Run application: 

    `rails server`


#### The application should be available in the browser at [localhost:3000](https://localhost:3000)