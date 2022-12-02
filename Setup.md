# Getting Started
## Step 1
Clone the repository to an appropriate folder (e.g.: /Documents/Projects).

You may use the following command to clone the project:

```
git clone git@github.com:bcgov/citz-imb-build-with-us-1.git
```

## Step Two
To run every micro-service (READ: product), use the following command in your terminal:

```
docker-compose up --build
```

To run a specific micro-service, use:

```
docker-compose up <micro-service-name> --build
```

The above command may also be used to build and run multiple micro-services by supplying additional micro-service names.

## Done!