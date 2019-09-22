## What does cron job expression looks like? And what does it mean?

Assuming that we've got an cron job expression $cronExpr '`* * * * *`'  
Noticing that the expression of cron job should contains 5 part.    
Each part of it respectively represents `'minute' 'hour' 'the day of the month' 'month' 'the day of the week'`.  
Only if all parts of the expression match the parts of $time($time is a timestamp) , then the $time will be set as ScheduledAt of the $schedule  

`$schedule = Mage::getModel('cron/schedule');`  
`$schedule->setJobCode($jobCode)`  
         `->setCronExpr($cronExpr)`  
         `->setStatus(Mage_Cron_Model_Schedule::STATUS_PENDING);`  
`$schedule ->trySchedule($time)`  

## What the rules are followed when determining 'cron job expression' matchs the time or not?

Now , it's time to explain how to figure out the part the expression matchs the part of time or not.  
`$isMatch=$schedule->matchCronExpression($partOfExpr,$partOfTime);`  

First of all, you have to know that how many types the $partOfExpr could be  
   **1: ALL  "`*`"  **
      In this situation , result will always be matching.  
   **2: Mutiple options**  "`\d,(\d,)*\d`".( we use 'Regular Expresion' to descrip this situation , \d means to be number)  
      In this situation ,  each `\d` will be used to try to match $partOfTime .Result will be matching if any of them matches $partOfTime.  
   **3: Modulus **  
      In this situation , $partOfExpr could be looks like "`$expr/$mod` or "`$expr`".  
      First one we call "Implicit  declaration" , the second one we call "Explicit declaration of $mod".  In Implicit  declaration , $mod will be treated as 1.  
     Now , we know how to figure out what $mod is . Next , We have to figure out what $from and $to are by $expr .  
     Then The expression `($num>=$from) && ($num<=$to) && ($num%$mod===0)` will be used to determin $partOfExpr matchs $partOfTime or not.  
     
     **Figure out $from and $to by  $expr**
     Here are three situations:  
     a: $expr is `*` , then $from is 0 and $to is 60  
     b: $expr is like `\d` , then $from is \d and $to is \d  
        For an instance :  $expr="12"  , then $from is 12 and $to is 12
     c: $expr is like `\d-\d`
        For an instance :  $expr="3-44"  , then $from is 3 and $to is 44

**Below is a demo to show some examples , you can run it in your Magento project to see the result**
      
`<?php`  
        `$schedule = Mage::getModel('cron/schedule');`

        `$conditions=array(`
            `array("expr"=>"*","num"=>3),`
            `array("expr"=>"1,2,3","num"=>3 ),`
            `array("expr"=>"*/3","num"=>3 ),`
            `array("expr"=>"1-12/3","num"=>3),`
            `array("expr"=>"1-13/6","num"=>3),`
            `array("expr"=>"1-13/2","num"=>6),`
            `array("expr"=>"12/3","num"=>3),`


        `);`

        `foreach($conditions as $condition)`
        `{`
            `extract($condition);`
            `$isMatch=$schedule->matchCronExpression($expr,$num);`

            `echo "<hr>","expression '$expr'' ".($isMatch?" ":"not ")."match num '$num''";`

        `}`
`?>`