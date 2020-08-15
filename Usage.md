## Install Magento version

`butter magento:install <version>`

Example: `butter magento:install 2.4.0` for installation 2.4.0 open source edition

Available options,

1. **--method** Allowed values zip or composer
2. **--edition** Allowed values community or enterprise
3. **--generate-profile** Allowed values small, medium, large or extra_large
4. **--sample-data** Allowed value y or n

## List Available Installations

`butter magento:list`

## Delete Installation

`butter magento:delete <installation-name>`

Example: `butter magento:delete 240` for deleteing 2.4.0 open source edition installation