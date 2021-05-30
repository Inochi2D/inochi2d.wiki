# Puppets
Puppets contains all the data that makes up an Inochi2D puppet, as well as makes sure that Drawables are updated and drawn accordingly to their draw order.

# Data Specification
## Puppet
The puppet is the root of every puppet in your scene.
| Type                      | Tag   | Value Data                                                  |
|---------------------------|-------|-------------------------------------------------------------|
| [PuppetMeta](#PuppetMeta) | meta  | Metadata of the puppet.                                     |
| Node                      | nodes | A tree of nodes starting from the auto-generated Root node. |

## PuppetMeta
The `meta` section of a puppet contains the meta information about a puppet
| Type     | Tag          | Value Data                                                                      |
|----------|--------------|---------------------------------------------------------------------------------|
| string   | name         | The name of the puppet                                                          |
| string   | version      | The semver version of Inochi2D used to export the puppet                        |
| string[] | authors      | An array of authors whom have contributed to the creation of the puppet         |
| string   | copyright    | (OPTIONAL) Copyright string for the puppet, usually first author                |
| string   | contact      | (OPTIONAL) Contact information of the (first) author, usually an email address. |
| string   | reference    | (OPTIONAL) URI of where the puppet originates, eg. BOOTH sale.                  |
| uint     | thumbnail_id | (OPTIONAL) Texture Id to be used as a thumbnail.                                |