This repo includes all scripts and tools being used by Citus projects. Scripts are mostly developed using python. Scripts in this repository could be used both manually and in pipelines. 

Installation

1. git clone --depth=1  https://github.com/citusdata/tools.git tools
2. python -m pip install -r tools/packaging_automation/requirements.txt

Packaging Tools

These are the scripts to be able to create packages for Citus Projects

[Update Package Properties](https://github.com/citusdata/tools/blob/develop/packaging_automation/update_package_properties.py)

This script is reponsible for updating version information in package configuration files

Usage

python -m tools.packaging_automation.update_package_properties --gh_token <gh-token> --prj_name [citus|citus_enterprise|pg_auto_failover|pg_auto_failover_enterprise] --tag_name <tag_name> [--fancy_version_no <version_no>] --email <email> --name <name> [--pipeline --exec_path <exec_path>]

--gh_token: Personal Access Token (PAT) for Github to be used
--prj_name: Project to be updated. 
--tag_name: Version to be released should be tagged in the project repo. This is the tag for the release. Should start with v e.g v10.2.0
--email: Email to be written in changelog and to author the PR
--name: Name to be written in changelog and to author the PR
--pipeline: If set, project code will not be cloned. 
--exec_path: If pipeline is set, this parameter is mandatory. Path of project packaging code and configuration files

If you are using without pipeline parameter, packaging project code is cloned and at the end of the operation cloned code weill be deleted.
If pipeline parameter is passed. then exec_path which is the path for the existing packaging code should be provided.

[Update PGXN](https://github.com/citusdata/tools/blob/develop/packaging_automation/update_pgxn.py)

This script updates pgxn configuration files and creates a PR for changes to be reviewed.

Usage

python -m tools.packaging_automation.update_pgxn --gh_token <github_token> --prj_ver <prj_ver>  [--pipeline --exec_path <exec_path>]

--gh_token: Personal Access Token (PAT) for Github to be used
--prj_ver: Project version to be released. It is the same as tag except this parameter does not start with v e.g. 10.2.0
--pipeline: If set, project code will not be cloned. 
--exec_path: If pipeline is set, this parameter is mandatory. Path of project packaging code and configuration files

If you are using without pipeline parameter, packaging project code is cloned and at the end of the operation cloned code weill be deleted.
If pipeline parameter is passed. then exec_path which is the path for the existing packaging code should be provided.

[Citus Package](https://github.com/citusdata/tools/blob/develop/packaging_automation/citus_package.py)

This script creates rpm and deb packages for the given os and distro

Usage 

python -m  tools.packaging_automation.citus_package --gh_token <gh_token> --platform [el/7|ol/7|el/8|debian/stretch|debian/buster|debian/bullseye|ubuntu/bionic|ubuntu/focal] --build_type [release|nightly] --secret_key <packaging_secret_key> --passphrase <packaging_passphrase> --output_dir <output_dir> --input_files_dir <input_dir>

--gh_token: Personal Access Token (PAT) for Github to be used
--platform: Platform of the package to be created
--build_type: Defines the package whethere release or nightly. Nightly packages are created from main branch, release packages are created from tag to be provided in pkgvars file in packaging files
--secret_key: gpg key to be used for signing packages after creating a local gpg key you can export as parameter and use it here
export PACKAGING_SECRET_KEY=$(gpg --batch --export-secret-keys -a <key identifier>| base64)
--passphrase: passphrase for the secret key
--output_dir: path of the packages to be created
--input_files:dir: Path of the packaging files to be used for packaging







