# Automatic Add-on Detection

By default, the logging system automatically attempts to determine which add-on is creating logs by analyzing the call stack:

1. It examines the namespace of the calling code (up to 10 levels in the call stack)
2. It extracts the first two parts of the namespace (e.g., `Sylphian\Example` from `Sylphian\Example\folder\subfolder`)
3. It verifies if a valid add-on with that ID exists in the XenForo system
4. If found, it uses that add-on ID for the log entry

For example, if your code is in the namespace `Sylphian\Example\folder\subfolder\ExampleFile`, the logger will automatically detect `Sylphian/Example` as the add-on ID.

```php
namespace Sylphian\Example\folder\subfolder;

use Sylphian\Library\Logger\Logger;

class ExampleFile
{
    public function exampleMethod($userData)
    {
        // The add-on ID will be automatically detected as "Sylphian/Example"
        Logger::info("New user registration", ["user_data" => $userData]);
    }
}
```