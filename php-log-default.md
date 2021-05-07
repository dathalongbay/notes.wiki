```
$fileLog = date("d_m_Y");
$pluginlog=ABSPATH."/logs/$fileLog.log";
$time = time();
$meg_log='['.date("Y-m-d H:i:s", $time).' request UTC] : '.print_r(" -- log date("Y-m-d H:i:s", $time) --",true).PHP_EOL;
error_log($meg_log, 3,$pluginlog);

$rawData = file_get_contents("php://input");
$meg_log='['.date("Y-m-d H:i:s", $time).' php://input UTC] : '.print_r($rawData,true).PHP_EOL;
error_log($meg_log, 3,$pluginlog);

$meg_log='['.date("Y-m-d H:i:s", $time).' request UTC] : '.print_r($_REQUEST,true).PHP_EOL;
error_log($meg_log, 3,$pluginlog);

$meg_log='['.date("Y-m-d H:i:s", $time).' header UTC] : '.print_r(getallheaders(),true).PHP_EOL;
error_log($meg_log, 3,$pluginlog);

$meg_log='['.date("Y-m-d H:i:s", $time).' server UTC] : '.print_r($_SERVER,true).PHP_EOL;
error_log($meg_log, 3,$pluginlog);
```