# Table of Contents
TODO

# Puppets
## Puppet
The puppet is the root of every puppet in your scene.
| Type                      | Tag   | Value Data                                                  |
|---------------------------|-------|-------------------------------------------------------------|
| [PuppetMeta](#PuppetMeta) | meta  | Metadata of the puppet.                                     |
| [Node](#Node)             | nodes | A tree of nodes starting from the auto-generated Root node. |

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

---

# Nodes
## Node
| Type                    | Tag       | Value Data                                                                                    |
|-------------------------|-----------|-----------------------------------------------------------------------------------------------|
| string                  | type      | The Node's [Type Id](https://github.com/Inochi2D/inochi2d/wiki/Nodes#official-typeids)        |
| uint                    | uuid      | The Node's [unique ID](https://github.com/Inochi2D/inochi2d/wiki/Nodes#uuids)                 |
| string                  | name      | (OPTIONAL) Name of the Node                                                                   |
| bool                    | enabled   | Whether the node is [enabled](https://github.com/Inochi2D/inochi2d/wiki/Nodes#enabled-status) |
| float                   | zsort     | Z Sorting base value                                                                          |
| [Transform](#transform) | transform | The Node's transform                                                                          |
| Node[]                  | children  | Child nodes                                                                                   |

## 

---

# Transforms
## Transform
Contains mixed 3D/2D transformation data.
| Type     | Tag        | Value Data                           |
|----------|------------|--------------------------------------|
| float[3] | trans      | Translation vector                   |
| bool[3]  | trans_lock | (OPTIONAL) Translation locking state |
| float[3] | rot        | Euler rotation vector                |
| bool[3]  | rot_lock   | (OPTIONAL) Rotation locking state    |
| float[2] | scale      | Scaling vector                       |
| bool[2]  | scale_lock | (OPTIONAL) Scaling locking state     |