# PHP Parallel Runner

Simple and lightweight PHP class for running multiple tasks in parallel using cURL multi-handle.

## Features

- **Minimal code** - Clean, straightforward implementation
- **Batch processing** - Automatically splits tasks into configurable batches
- **Easy integration** - Just include one file
- **Multiple instances** - Run multiple runners simultaneously
- **Context execution** - Code executes in your application context

## Installation

Simply include the file:
```php
include 'parallel_runner.php';
```

## Usage

### 1. Create a worker file

**worker.php:**
```php
<?php
include 'parallel_runner.php';
Parallel_Runner::handle_worker();
```

### 2. Use in your application
```php
<?php
include 'parallel_runner.php';

// Create runner with worker URL and batch size (default: 20)
$runner = new Parallel_Runner('https://yoursite.com/worker.php', 20);

// Add tasks
for ($i = 0; $i < 1000; $i++) {
    $runner->add_task("task_$i", '
        $result["url"] = "https://api.example.com/item/' . $i . '";
        $result["data"] = file_get_contents($result["url"]);
    ');
}

// Run all tasks in parallel batches
$results = $runner->run();

// Process results
foreach ($results as $key => $result) {
    echo $key . ": " . $result['data'] . "\n";
}
```

## How It Works

1. You add tasks as PHP code strings
2. Runner sends HTTP POST requests to the worker URL in parallel batches
3. Worker executes the code using `eval()`
4. Results are collected in `$result` array and returned as JSON
5. Runner aggregates all results and returns them

## Parameters

**Constructor:**
- `$worker_url` (string) - URL of your worker.php file
- `$batch_size` (int, default: 20) - Number of tasks to run simultaneously

**Methods:**
- `add_task($key, $code)` - Add a task with unique key and PHP code to execute
- `run()` - Execute all tasks and return results array
- `handle_worker()` (static) - Process incoming task (use in worker.php)

## Example: API Requests
```php
$runner = new Parallel_Runner('https://mysite.com/worker.php', 30);

$urls = ['https://api1.com', 'https://api2.com', 'https://api3.com'];

foreach ($urls as $i => $url) {
    $runner->add_task("api_$i", sprintf(
        '$result["response"] = file_get_contents(%s);',
        var_export($url, true)
    ));
}

$results = $runner->run();
```

## Security Notice

⚠️ **Warning:** This script uses `eval()` to execute code. Only use it in trusted environments where you control the code being executed. Never expose the worker endpoint to untrusted users.

## Requirements

- PHP 7.0+
- cURL extension
- Sufficient PHP-FPM workers for desired parallelism

## Performance Tips

- Set `batch_size` based on your server's `pm.max_children` setting in PHP-FPM
- For 1-second tasks: 10-20 parallel tasks is usually safe
- Monitor server load and adjust batch size accordingly

## License

MIT
