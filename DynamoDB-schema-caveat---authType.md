## The Situation

In the codebase, the schema located at:

     Amplify > backend > API > authmodel > schema.graphql

includes the following @manyToMany configuration (these models includes more attributes but this example has been simplified).

    type Location @model {
      locNick: String! @primaryKey
      locName: String!
      subs: [User] @manyToMany(relationName: "LocationUser")

      ......
       
    }

    type User @model {
      name: String!
      sub: String! @primaryKey
      locs: [Location] @manyToMany(relationName: "LocationUser")
    }

Under the hood, this creates a new DynamoDB table named `LocationUser` that will appear in the DynamoDB console and can be queried and mutated in AppSync, but does NOT appear in the schema found in the codebase.

This table is necessary so that we can assign a specific `authType` to each combination of Location and User.  For example, a manager for Kraken Avila may have one auth level for that location, but may have a lesser auth level for Kraken Bonetti where they are not a manager.

## The Problem

I have not been able to find a way to create the attribute `authType` on the table `LocationUser` through the `schema.graphQL` in the codebase.  The only way I have been able to do it so far is by going into AppSync, entering the schema through the console, adding the attribute, and saving the following schema:


    type LocationUser {
    	id: ID!
    	authType: Int
    	locationID: String!
    	userID: String!
    	location: Location!
    	user: User!
    	createdAt: AWSDateTime!
    	updatedAt: AWSDateTime!
    }

This works, but it's a hack and on every `amplify push`, you'll need to go back in and add the `authType` attribute again.  The authType data in the database remains safe, but graphQLs ability to query it is broken by every `amplify push`.

## Solution?

I suspect that the solution lies in the `schema.graphQL` file found in the `/build` folder of the `/authmodel` folder?