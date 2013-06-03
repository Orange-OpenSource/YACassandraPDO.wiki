# Usage
## Connection

The DSN format matches the following syntax:

    "cassandra:[host=ip_address;port=port_number],+"

Sample connections syntaxes:

    "cassandra:host=10.0.0.1;port=9160,host=10.0.0.2;port=9162;cqlversion=3.0.0"
    "cassandra:host=localhost;port=9160"

The connection respects the PDO construction:

    $db_handle = new PDO("cassandra:host=localhost;port=9160", $username, $password);

## Request Execution
### Direct execution

    $db_handle->exec ("UPDATE mytable SET my_int=42 WHERE my_key='awesome');

### Prepared statements

    $stmt = $db_handle->prepare ("SELECT my_int FROM my_table WHERE my_key=:key;");
    $stmt->bindValue(':my_key, 'awesome');
    $stmt->execute(':my_key, 'awesome');
    print_r($stmt->fetch(PDO::FETCH_ASSOC));

### Binding

# Special types representation
## Decimal type
Cassandra decimal type is implemented using variable precision.
This means that according to the actual size of the unscaled value (uv), the uv can be stored on an integer or a n bytes number.

PHP has no core support for multiprecision numbers. To avoid to add dependencies on external libraries such as GMP, the values are returned as an array representing the uv as is:

| Value        | Type        | Explanation |
|--------------|-------------|-------------|
| scale_factor | int | 10 power - scalefactor |
| unscaled_val | int,long | Least significant part (1 time)|
| unscaled_val | long | (0..n times) |
| unscaled_val | int,long | (0,1 time) Most significant part|

E.G 4242.21 would be represented as follow:

| Value   | Type         | Explanation |
|---------|--------------|-------------|
|2| int | scale factor|
|424221| long | unscaled_val|

112233445566778899.112233445566778899 would be represented as follow:

| Value   | Type         | Explanation |
|---------|--------------|-------------|
|18| int | scale factor|
|8234495237290528275 | long | unscaled_val|
|6084187275451764| int| unscaled_val Most significant type| 

The value can be calculated like this:
 8234495237290528275 + 6084187275451764 * 2 power 64