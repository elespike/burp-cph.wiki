If you need to issue a macro whose final response contains the value you need, simply configure the macro in Burp and utilize the appropriate field in CPH to extract the value using a given regular expression.

Note that a Session Rule must be configured so that, after the macro is called, Burp will invoke CPH with the relevant macro items.