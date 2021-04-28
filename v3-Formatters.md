# v3 Formatters

The following changes apply for all the commands which supported these variables
* Changes
    * User and Member types are now seperate this means in something which gives both you can no longer do `{user.colour}` or `{user.joined}` and instead would have to do `{member.colour}` and `{member.joined}` assuming the user variable is a User type and the member variable is a Member type

* Added
    * Assume `time` is a DateTime type. Added `{time.day}`, gives the day of the month of a specified time. Return type is an Integer
    * Assume `time` is a DateTime type. Added `{time.month}`, gives the month of the year of a specified time. Return type is an Integer
    * Assume `time` is a DateTime type. Added `{time.year}`, gives the the year of a specified time. Return type is an Integer
    * Assume `list` is a List type. Added `{list.length}`, gives you the length of the list. Return type is an Integer
    * Assume `list` is a List type. Added `{list.empty}`, true or false based on the List size being 0 or not. Return type is a Boolean
    * Assume `server` is a Server type. Added `{server.owner}`, gives the owner of the server. Return type is a Member
    * Assume `server` is a Server type. Added `{server.boosts}`, gives the amount of boosts the server has. Return type is an Integer
    * Assume `server` is a Server type. Added `{server.boosters}`, gives a list of members that are boosting the server. Return type is a List of Member
    * Assume `channel` is a Voice Channel type. Added `{channel.bitrate}`, gives the bitrate of a voice channel. Return type is an Integer
    * Assume `channel` is a Voice Channel type. Added `{channel.limit}`, gives the user limit of a voice channel. Return type is an Integer
    * Assume `channel` is a Text Channel type. Added `{channel.slowmode}`, gives the slowmode of a text channel. Return type is an Integer
    * Assume `thing` is either a Role or Member type. Added `{thing.permissions}`, gives a List of Permissions of a role or user. Return type is a List of Permission
    * Assume `permission` is a Permission type. Added `{permission.name}`, gives the name of a permission. Return type is a String
    * Assume `permission` is a Permission type. Added `{permission.raw}`, gives the raw value of a permission. Return type is an Integer
    * Assume `member` is a Member type. Added `{member.roles}`, gives a list of roles that the member has. Return type is a List of Role
    * Assume `member` is a Member type. Added `{member.user}`, gives the user of a member. Return type is a User.
    * Assume `member` is a Member type. Added `{member.nickname}`, gives the nickname of a member. Return type is a String.
    * Assume `user` is a User type. Added `{user.badges}`, gives all the badges of a user which discord allow you to know about (Nitro being a big one you're not able to get) Return type is an List of Badge
    * Assume `badge` is a Badge type. Added `{badge.name}`, gives the badge name. Return type is a String 
    * Assume `badge` is a Badge type. Added `{badge.raw}`, gives the raw value of a badge. Return type is an Integer
    * Assume `badge` is a Badge type. Added `{badge.offset}`, gives the id/offset of a badge. Return type is an Integer

* Functions
    * Added `equals`, allows you to compare two objects to see if they are equal like so `{number.equals(1)}`
    * Added `notEquals`, allows you to compare two objects to see if they are not equal like so `{number.notEquals(1)}`
    * Added `gt`, allows you to compare two numbers to see if the first number is greater than the other like so `{number.gt(1)}`
    * Added `gte`, allows you to compare two numbers to see if the first number is greater than or equal the other like so `{number.gte(1)}`
    * Added `lt`, allows you to compare two numbers to see if the first number is less than the other like so `{number.lt(1)}`
    * Added `lte`, allows you to compare two numbers to see if the first number is less than or equal the other like so `{number.lte(1)}`
    * Added `multiply`, allows you to multiply a number like so `{number.multiply(10)}`
    * Added `add`, allows you to add to a number like so `{number.add(10)}`
    * Added `subtract`, allows you to subtract from a number like so `{number.subtract(10)}`
    * Added `divide`, allows you to divide a number like so `{number.divide(10)}`
    * Added `format`, allows you to format a Integer to a String like so `{number.format(,##0.##)}` following [DecimalFormat](https://docs.oracle.com/javase/7/docs/api/java/text/DecimalFormat.html#:~:text=Symbol)
    * Added `plusDays`, allows you to add days to a DateTime like so `{time.plusDays(10)}`
    * Added `plusHours`, allows you to add hours to a DateTime like so `{time.plusHours(10)}`
    * Added `plusSeconds`, allows you to add seconds to a DateTime like so `{time.plusSeconds(10)}`
    * Added `difference`, allows you to find the difference in seconds between 2 DateTime types like so `{time.difference({time.plusDays(1)})}`
    * Added `format`, allows you to format a DateTime to a String like so `{time.format(dd/MM/uuuu)}` following [DateTimeFormatter](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html#:~:text=Symbol)
    * Added `substring`, allows you to manipulate a Strings size like so `{string.substring(0,3)}`. Assume the string is `Shea` this would then be converted to `She`
    * Added `map`, allows you to map a List like so `{list.map({this.substring(0,-1)})}`. Assume the List is `[cat, dog, fish]` this would then be converted to `[ca, do, fis]`
    * Added `filter`, allows you to filter a List based on a condition like so `{list.filter({this.notEquals(cat)})}`. Assume the List is `[cat, dog, fish]` this would then be converted to `[dog, fish]`
    * Added `get`, allows you to get an element in a List at a specific index like so `{list.get(0)}`
    * Added `sum`, allows you to sum a List of numbers like so `{list.sum()}`. Assume the List is `[1, 2, 3]` this would be converted to an Integer of `6`
    * Added `subList`, allows you to manipulate a List size like so `{list.subList(0,-1)}`. Assume the List is `[cat, dog, fish]` this would be converted to `[cat, dog]`
    * Added `int`, allows you to get a random number on a Random type like so `{random.int(100)}`

* Static Functions
   * Added `number`, allows you to reference a Number without having a variable like so `{number(100)}`
   * Added `string`, allows you to reference a String wtihout having a variable like so `{string(hello)}`
   * Added `set`, allows you to set a variable to shorten your formatters like so `{set(ten,{number.multiply(10)}).divide(5)} {ten}` this would return `10 50` assuming `number` is 5
    