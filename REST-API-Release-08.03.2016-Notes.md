The following updates were supplied with the REST API release from 08.03.2016:
* Resource which is responsible for aggregation by date and product acquire the following methods:
  * **GET api/products/{productId}/aggregate/quantity/byDate/{aggregationFunction}**. Aggregates quantity of a particular product within checks by date using arbitrary aggregation function.
  * **GET api/products/{productId}/aggregate/values/byDate/{aggregationFunction}**. Aggregate values of a particular product within checks by date using arbitrary aggregation function
  * **GET api/products/{productId}/forecast/quantity/byDate/{aggregationFunction}**. Forecast quantity of a particular product within checks aggregated by date using arbitrary aggregation function.
  * **GET api/products/{productId}/forecast/value/byDate/{aggregationFunction}**. Forecast value of a particular product within checks aggregated by date using arbitrary aggregation function.

* Resource which is responsible for aggregation by date and store (aka checks aggregation) acquire the following methods:
  * **GET api/checks/aggregation/byDateAndStore/{aggregationFunction}**. Aggregates check value (sum of check item's values) by date and store using arbitrary aggregation function.
  * **GET api/checks/forecast/byDateAndStore/{aggregationFunction}**. Build forecast for checks values aggregated by date and store using arbitrary aggregation function.

* Resource which is responsible for aggregation by date, store and product acquire the following methods:
  * **GET api/products/{productId}/aggregate/quantity/byStoreAndDate/{aggregationFunction}**. Aggregates quantity of a particular product within a check and a particular store (storeId passed as a query parameter) aggregated by date using arbitrary aggregation function.
  * **GET api/products/{productId}/aggregate/value/byStoreAndDate/{aggregationFunction}**. Aggregates value of a particular product within a check and a particular store aggregated by date using arbitrary aggregation function. 
  * **GET api/products/{productId}/forecast/quantity/byStoreAndDate/{aggregationFunction}**. Forecast quantity of a particular product within a check and a particular store aggregated by date using arbitrary aggregation function.
  * **GET api/products/{productId}/forecast/value/byStoreAndDate/{aggregationFunction}**. Forecast values of a particular product within a check and particular store aggregated by date using arbitrary aggregation function.

* Resource which is responsible for aggregation by store and product acquire the following methods:
  * **GET api/products/{productId}/aggregate/quantity/byStore/{aggregationFunction}**. Aggregates quantity of a particular product within a check aggregated by store using arbitrary aggregation function.
  * **GET api/products/{productId}/aggregate/value/byStore/{aggregationFunction}**. Aggregates values of a particular product wiyhin a check aggregated by store using arbitrary aggregation function.

* Resource which is responsible for meta information retrieving acquire the following methods:
  * **GET api/meta/products/all**. Retrieves all products information (id and name).
  * **GET api/meta/products/{id}**. Retrieves product information (id and name) for product id.

Common notes:
  * All endpoints (addresses for REST interfaces, response model, etc.) which existed before are preserved in this release. This should eliminate harm to the current client.
  * The set of aggregation functions which is expected to be used is like the follow: **{min, avg, max, sum, count}**.

For more details please see Swagger docs.