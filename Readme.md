## Docker installation

- Install docker
- Create a network - docker network create user_project
- Start postgres
   - docker run --network user_project --name postgres -e POSTGRES_PASSWORD=password -d -p 5432:5432 postgres
- Build the image - `docker build --network=host -t user_project`
- Start the image - `docker run -e DATABASE_URL=postgressql://postgres:password@postgres:5432/postgres --network user_project -p 3000:3000 user_project`