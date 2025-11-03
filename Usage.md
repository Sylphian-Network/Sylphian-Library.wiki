# Usage

The Sylphian Library provides a standardised logging system that follows the PSR-3 logging interface. This page explains how to integrate and use logging functionality in your XenForo add-ons.

## Basic Usage

The simplest way to use the logging system is through the static `Logger` class:

```php
use Sylphian\Library\Logger\Logger;

// Log messages with different severity levels
Logger::info("User profile updated successfully");
Logger::warning("Invalid form submission attempt", ["form_data" => $formData]);
Logger::error("Failed to process payment");
Logger::debug("Debug information", ["debug_data" => $debugData]);
```

### Universal log method

If you want to specify the severity level manually you can also use the universal `log` method:

```php
use Sylphian\Library\Logger\Logger;
use Psr\Log\LogLevel;

Logger::log(LogLevel::INFO, "User profile updated successfully"); 
Logger::log(LogLevel::INFO, "User profile updated successfully", ["user_id" => $userId]);
Logger::withAddonId('Vendor/Addon')->log(LogLevel::INFO, "User profile updated successfully");
```

### loggedError method

In your controller actions, you can use the `loggedError` method to log errors and return a response:

```php
public function actionExample(): Error
{
    return Logger::loggedError('This is an example error');
}
```

You can still manually set the add-on id and pass details:

```php
public function actionExample(): Error
{
    return Logger::withAddonId("Vendor/Addon")->loggedError('This is an example error', ["errorDetails" => "This is an example error details"]);
}
```

### Specifying Add-on ID

If you need to specify an add-on ID explicitly, you can use the `withAddonId` method:

```php
use Sylphian\Library\Logger\Logger;

Logger::withAddonId("Vendor/Addon")->info("Configuration updated");
```

## Alternative Usage

While the static `Logger` class provides the most convenient way to use the logging system, you can also directly use the `AddonLogger` class for more advanced usage patterns.

### Creating an AddonLogger Instance

You can create an instance of the `AddonLogger` class using the static factory method:

```php
use Sylphian\Library\Logger\AddonLogger;

$logger = AddonLogger::create('Vendor/Addon');
```

The method takes an optional parameter:

1. An add-on ID to use for all logs from this instance

### Using the Logger Instance

Once you have an instance, you can call any of the PSR-3 logging methods:

```php
$logger->info('User logged in', ['user_id' => $userId]);
$logger->error('Failed to process payment', ['transaction_id' => $transactionId]);
```