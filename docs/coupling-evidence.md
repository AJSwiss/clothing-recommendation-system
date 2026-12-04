## Code Evidence
- Client and API. The Card component uses item.image_url and item.match_score to show recommendations. If the API renames either field, the client needs to be updated.
- API and recommendation Engine In app.js, the API reads clothing items from the database and calls scoreItem(item, ctx.preferences, ctx) to calculate each item’s match score
- Server startup and catalog import.  In server.js, await importCatalog() runs before app.listen(...). This means that the server is waiting for the catalog to finish before approving the requests.
