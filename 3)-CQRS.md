## :scissors: CQRS

Segregation between Commands and Queries, with isolated databases and different models

![](docs/cqrs_layer_diagram.png)

### :arrow_down: Command Stack

Has direct access to business rules and is responsible for only writes in the application.

Below you can find a basic interaction between components in the **Command Stack**:

![](https://github.com/fals/cqrs-clean-eventual-consistency/blob/master/docs/create_card_interaction.png)

### :arrow_up: Query Stack

Responsible to provide data to consumers of your application, containing a simplified and more suitable model for reading, with calculated data, aggregated values and materialized structures.

The fallowing image contains the basic interaction between components in the **Query Stack**:



![](https://github.com/fals/cqrs-clean-eventual-consistency/blob/master/docs/get_card_list_interaction.png)

## :envelope: Message Broker

Given the physical isolation of data stores, **Command Stack** and **Query Stack** must communicate to synchronize data. This is done here using a Message Broker.

![](https://github.com/fals/cqrs-clean-eventual-consistency/blob/master/docs/sync_write_read.jpg)
