# Goals
* Define a new local authority
* Use the new local authority

# Explanation
Local authorities provide a way to specify a local controlled vocabulary.  A local authority can be either a simple list of terms or a list of terms, each of which has an ID and, optionally, an active/inactive flag.  

Local authorities are specified in YAML files, one for each local authority. By default, local authority YAML files are located in config/authorities/ . This location can be changed by editing the :local_path entry in config/authorities.yml. Relative paths are assumed to be relative to Rails.root.

Local authority YAML files are named for the local controlled vocabulary they represent. For example, a YAML file for a "states" local authority would be named states.yml.

# Steps

### Step 1: 