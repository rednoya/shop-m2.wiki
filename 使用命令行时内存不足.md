/opt/plesk/php/7.1/bin/php bin/magento indexer:reindex

/opt/plesk/php/7.1/bin/php bin/magento deploy:mode:set developer

/opt/plesk/php/7.1/bin/php bin/magento deploy:mode:set production -s

/opt/plesk/php/7.1/bin/php -dmemory_limit=1G bin/magento setup:di:compile

/opt/plesk/php/7.1/bin/php bin/magento setup:upgrade

/opt/plesk/php/7.1/bin/php bin/magento setup:static-content:deploy

/opt/plesk/php/7.1/bin/php bin/magento cache:clean

/opt/plesk/php/7.1/bin/php bin/magento cache:flush

/opt/plesk/php/7.1/bin/php -dmemory_limit=1G bin/magento setup:static-content:deploy -f

chown -R com_shop_usr:psacln httpdocs/*