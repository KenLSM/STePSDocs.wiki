Welcome to the STePSDocs wiki!

### Backend Architecture
- Fronted by load balancer, splits between s2 and s3
- DB: Running Mongo on server 1
- Servers: API/WEB on server 2/3
- Test DB: Running Mongo on server 4