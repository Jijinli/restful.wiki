1 装插件 yii2-oauth2-server (https://github.com/Filsh/yii2-oauth2-server/tree/7651db3198e073bb156494e36738b9036cc2eedd

2 在项目中新建一个restful文件,在配置文件中配置

3 配置index文件

require(__DIR__ . '/../../vendor/autoload.php');
require(__DIR__ . '/../../vendor/yiisoft/yii2/Yii.php');

$config = yii\helpers\ArrayHelper::merge(
    require(__DIR__ . '/../../common/config/main.php'),
    require(__DIR__ . '/../config/restful.php')
);

安装插件 https://github.com/guzzle/guzzle

在envvars-dev配置中<?php require_once 'ext/Encrypt.php';

4.参考文档 http://www.ruanyifeng.com/blog/2014/05/oauth_2_0.html?spm=0.0.0.0.TbQtUH

$_SERVER['DB_HOST']               = '192.168.1.240';

$_SERVER['DB_NAME']                = 'mp_dev';

$_SERVER['DB_USER']                    = Encrypt::getStringByKey('DB_USER');

$_SERVER['DB_PASS']                    = Encrypt::getStringByKey('DB_PASS');

$_SERVER['REST_BASE_URL']              = 'http://127.0.0.1:8080/restful/web/v1';

$_SERVER['REST_CLIENT_ID']             = Encrypt::getStringByKey('REST_CLIENT_ID');

$_SERVER['REST_CLIENT_SECRET']         = Encrypt::getStringByKey('REST_CLIENT_SECRET');

$_SERVER['MONGODB_HOST']               = '192.168.1.240';

$_SERVER['MONGODB_PORT']               = '27017';

$_SERVER['MONGODB_NAME']               = 'mp_dev';

$_SERVER['MONGODB_USER']               = Encrypt::getStringByKey('MONGODB_USER');

$_SERVER['MONGODB_PASS']               = Encrypt::getStringByKey('MONGODB_PASS');

$_SERVER['REST_BASE_URL_CLIENT_V2']    = 'http://127.0.0.1:8080/fxc/v1';

$_SERVER['REST_BASE_URL_AFFILIATE_V2'] = 'http://127.0.0.1:8080/fxa/v1';

$_SERVER['FRONTEND_WEB']               = 'http://127.0.0.1:8080/frontend/web';

$_SERVER['AGENT_EMAIL']                = 'jin.chen@starlight-sms.com';

$_SERVER['RAND_AFFILIATES']            = [];

$_SERVER['SUPPER_AFFILIATE']           = [];

$_SERVER['SMTP_HOST']                  = 'smtp.gmail.com';

$_SERVER['SMTP_USERNAME']              = Encrypt::getStringByKey('SMTP_USERNAME');

$_SERVER['SMTP_PASSWORD']              = Encrypt::getStringByKey('SMTP_PASSWORD');

$_SERVER['USE_FILE_TRANSPORT']         = false;

$_SERVER['CLIENT_APNS_ARN_IOS']        = 'arn:aws:sns:us-east-1:614324858146:app/APNS_SANDBOX/Fixed-Client-IOS';

$_SERVER['CLIENT_APNS_KEY_IOS']        = 'APNS_SANDBOX';

$_SERVER['CLIENT_APNS_ARN_ANDROID']    = 'arn:aws:sns:us-east-1:614324858146:app/GCM/Fixed-Client-Android';

$_SERVER['CLIENT_APNS_KEY_ANDROID']    = 'GCM';

$_SERVER['AFFILIATE_APNS_ARN_IOS']     = 'arn:aws:sns:us-east-1:614324858146:app/APNS_SANDBOX/Fixed-Proc-IOS';

$_SERVER['AFFILIATE_APNS_KEY_IOS']     = 'APNS_SANDBOX';

$_SERVER['AFFILIATE_APNS_ARN_ANDROID'] = 'arn:aws:sns:us-east-1:614324858146:app/GCM/Fixed-proc-Android';

$_SERVER['AFFILIATE_APNS_KEY_ANDROID'] = 'GCM';

$_SERVER['AWS_ACCESS_KEY']             = Encrypt::getStringByKey('AWS_ACCESS_KEY');

$_SERVER['AWS_ACCESS_SECRET']          = Encrypt::getStringByKey('AWS_ACCESS_SECRET');

$_SERVER['CUSTOMER_ID_PREFIX']         = 'client-dev-';

$_SERVER['SMS_KEY']                    = Encrypt::getStringByKey('SMS_KEY');

$_SERVER['SMS_SECRET']                 = Encrypt::getStringByKey('SMS_SECRET');

$_SERVER['BRAIN_TREE_MERCHANT_ID']     = Encrypt::getStringByKey('BRAIN_TREE_MERCHANT_ID');

$_SERVER['BRAIN_TREE_PUBLIC_KEY']      = Encrypt::getStringByKey('BRAIN_TREE_PUBLIC_KEY');

$_SERVER['BRAIN_TREE_PRIVATE_KEY']     = Encrypt::getStringByKey('BRAIN_TREE_PRIVATE_KEY');

$_SERVER['RANDOM_PASSWORD_STRING']     = '123456789abcdefghjkmnpqrstuvwxyz';

$_SERVER['RANDOM_PASSWORD_LENGTH']     = 6;

$_SERVER['SET_PASSWORD_FAILURE_TIME']  = 172800;

$_SERVER['FAILUER_TIME']               = 172800;

$_SERVER['ORDER_PAST_BID_TIME']        = 24 * 3600;

$_SERVER['ORDER_HIRE_QUITED_TIME']     = 2 * 24 * 3600;

$_SERVER['ORDER_NOTICE_EVALUATE_TIME'] = 5 * 24 * 3600;

$_SERVER['ORDER_EVALUATE_TIME']        = 7 * 24 * 3600;