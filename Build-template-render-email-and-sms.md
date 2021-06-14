```
<?php
$searchVal = ["{user}", "{location}", "{gender}"];

$replacSomething = ["hùng", "hà nội", "nam"];
$subjectVal = "{user} địa chỉ {location} giới tính {gender}";

echo str_replace ( $searchVal, $replacSomething, $subjectVal );
```