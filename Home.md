<?php

require "data/permssion.php";

$token="96963131";

$id=$_GET["id"];

$date=$_GET["date"];

if($token!=$_GET["token"]){

exit(json_encode(array("code"=>false,"msg"=>"身份验证失败，无法添加"),JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES));

}

$num=rand(111111111,999999999);

$perm=new permssion();

$result=$perm->Add(10086,112233,2);

echo json_encode($result,JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES);