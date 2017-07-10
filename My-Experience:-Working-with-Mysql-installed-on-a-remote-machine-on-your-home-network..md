## The Problem:   

I have a MySql server installed on 1 of my Ubuntu machine, I am trying to access mysql in a php code running on my MAC. By default I am using the following details as per standard `mysqli_connect()` method. However I am getting following error when I try to run the code.

### PHP Code.   
    <?php
    $servername = "192.168.1.10";`   
    $username = "badal";`  
    $password = "**********";
    // Create connection
    $conn = mysqli_connect("$servername", "$username", "$password","badal","3306");
    #$conn = mysqli_connect( [$host, $user, $password, $database, $port, $socket])
    
    // Check connection
    if (!$conn) {
    die("Connection failed: " . mysqli_connect_error() );
    }
    echo "Connected successfully";
    ?>

### Error:  
    Warning: mysqli_connect(): (HY000/2002): Connection refused in 
    /Users/badalsingh/Workspace/Projects/PHP/myProject/connectMySql.php on line 6                             
    Connection failed: Connection refused
### Diagnosis:
To better understand the problem, I tried to login to mysql server from the localhost as I am logging from a remote machines. I am getting almost the same error as shown above.   

    badal@192.168.1.10:~$ mysql -u badal -h 192.168.1.10 -p
    Enter password: 
    ERROR 2003 (HY000): Can't connect to MySQL server on '192.168.1.10' (111)

### The Fix:   
To fix the problem, I had to edit the config file present on my ubuntu machine as follows `/etc/mysql/my.cnf`.   
The line `bind-address		= 127.0.0.1` had to be commented out, by putting hash symbol in front of it.

Once the file is exited, we need to restart the mysql on ubuntu machine by using the command.    
`sudo service mysql restart`

# I need to attach screenshots and more info to complete this wiki. To be Continued....