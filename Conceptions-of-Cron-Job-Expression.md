# What does cron job expression looks like? And what does it mean?

Assuming that we've got an cron job expression $cronExpr '`* * * * *`'  
Noticing that the expression of cron job should contains 5 part.    
Each part of it respectively represents `'minute' 'hour' 'the day of the month' 'month' 'the day of the week'`.  
Only if all parts of the expression match the parts of $time($time is a timestamp) , then the $time will be set as ScheduledAt of the $schedule  

`$schedule = Mage::getModel('cron/schedule');`  
`$schedule->setJobCode($jobCode)`  
         `->setCronExpr($cronExpr)`  
         `->setStatus(Mage_Cron_Model_Schedule::STATUS_PENDING);`  
`$schedule ->trySchedule($time)`  

# What the rules are followed when determining 'cron job expression' matchs the time or not?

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
     Then The expression `($num>=$from) && ($num<=$to) && ($num%$mod===0)` will determin $partOfExpr matchs $partOfTime or not.  
     
     **Figure out $from and $to by  $expr**
       3.2:  About how to figure out what $from and $to are  
             3.2.1:

      
I assume that you are trying to match $expr with $num ,here are several situations and variables ($expr,$from,$to,$mod)
you need figure out what they really are
situation 
1: if the $expr is `* `
always be treated as ture

situation 2: if the $expr is like '\d,\d,\d'
every single number(\d) will be used to match $num , this situation will be treated as ture if there is any one of them equal to $num

situation 3: '$expr' means to be '$form-$to/$mod '
In this situation : the rule of matching will to be '($num>=$from) && ($num<=$to) && ($num%$mod===0);'
Next, I'll tell how to figure out what $form/$to/$mod is by $expr

For $mod ,there are two situations.
If $epxr doesn't contain '/' , then $mod will be 1 ;
If $epxr can be separated by '/' into two parts ,then the second part will be tread as $mod
For some instances:
$mod will be 1 in those $expr '*' or '12' or '20-30'
$mod will be 3 in the $expr '*/3' or '12/3' or '20-30/3'

For $from and $to , there are several situations.
If $expr is '*' or '*/$mod' , then $form is 0 and $to is 60
If $expr is '12' or '12/$mod' , then $form is 12 and $to is 12
If $expr is '20-30/$mod' or '20-30/$mod' , then $form is 20 and $to is 30

expression '*'' match num '3''
expression '1,2,3'' match num '3''
expression '*/3'' match num '3''
expression '1-12/3'' match num '3''
expression '1-13/6'' not match num '3''
expression '1-13/2'' match num '6''
expression '12/3'' not match num '3''