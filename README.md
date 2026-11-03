# adftest
My ADF tests

## Repository structure

| Path | Contents |
| --- | --- |
| [pipeline](pipeline/) | Data ingestion and orchestration pipelines |
| [dataflow](dataflow/) | Mapping data flows |
| [dataset](dataset/) | Source and destination dataset definitions |
| [linkedService](linkedService/) | Connections to external services |
| [factory](factory/) | Data Factory definitions |
| [integrationRuntime](integrationRuntime/) | Integration runtime configuration |
| [managedVirtualNetwork](managedVirtualNetwork/) | Network and private endpoint configuration |
| [templates](templates/) | Reusable pipeline templates |
| [trigger](trigger/) | Pipeline triggers |
| [publish_config.json](publish_config.json) | Publishing configuration |

Keep the Azure Data Factory resource folders at the repository root so Git
integration continues to find them. Edit resources through Data Factory Studio
or update their JSON definitions in the corresponding folder.
