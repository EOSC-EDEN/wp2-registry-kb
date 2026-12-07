# Create a FAIRiCat linkset

A FAIRiCat linkset lists the services of a repository, such as an OAI-PMH endpoint or a SPARQL endpoint, with links to their machine-readable descriptions and documentation. The registry harvester reads it to find the services of a repository. This guide writes a linkset with the LinkSet editor of the registry and publishes it on the repository's website. The format is defined in the [FAIRiCat specification](https://signposting.org/FAIRiCat/).

## Start the editor

Open <https://eden-registry.vm.fedcloud.eu/linkset-editor> and choose one of the two options.

- **Start new from scratch** opens an empty editor.
- **Import** starts from an existing linkset. Choose a tab:
    - **Upload File** reads a linkset JSON file from your computer.
    - **URL download** fetches a linkset from a web address. Some servers refuse these requests from a browser.
    - **Registry** loads the services that the registry already holds for a repository. Choose the repository and click **Retrieve LinkSet**.

  Then click **Import & edit**.

## Describe each service

Each service is one card. Click **Add service** for more.

1. In **URL**, enter the base address of the service, for example `https://example.org/oai`. The linkset calls this the anchor.
2. Add links under the three relations:
    - **Description**: a machine-readable description of the service, such as an OpenAPI file.
    - **Documentation**: human-readable documentation or the specification the service follows.
    - **Metadata**: further information about the service.
3. For each link, enter its URL and, if known, its media type such as `application/json`. Click **Check URL** to confirm that the link is reachable.

The **Validation** panel lists problems as you type and shows "LinkSet draft is valid." when the linkset is complete. The preview next to it shows the linkset as it will be exported.

## Publish the linkset

1. Click **Download Linkset JSON**. The browser saves `fairicat-linkset.json`.
2. Publish the file on your repository's website at `/.well-known/api-catalog`, with the media type `application/linkset+json`, as the FAIRiCat specification describes.

The editor does not store linksets. The registry shows the new services after the next harvest of your repository.
