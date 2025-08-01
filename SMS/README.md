# 📲 PHP SMS Template with Dynamic Placeholders

This project demonstrates how to generate dynamic SMS messages using PHP with placeholders. It’s suitable for sending personalized webinar invitations, event reminders, or project notifications using variables or templating.

---

## 🧾 Template Format

The base message template:
```php
"Mr {$name}, you are invited to attend the webinar session at {$place} to help finish the {$project} by {$day}."


### ✅ 1. Basic Usage

Replace the placeholders directly with PHP variables.

``` php code
<?php
$name = "John Doe";
$place = "Zoom Room 3";
$project = "CRM Upgrade";
$day = "Monday, August 5th";

$message = "Mr {$name}, you are invited to attend the webinar session at {$place} to help finish the {$project} by {$day}.";

echo $message;
?>
```

**Output:**

```text
Mr John Doe, you are invited to attend the webinar session at Zoom Room 3 to help finish the CRM Upgrade by Monday, August 5th.

```

### 🔁 2. Function-Based Template

Encapsulate the message generation in a reusable function.

``` php code 
<?php
function generateSms($name, $place, $project, $day) {
    return "Mr {$name}, you are invited to attend the webinar session at {$place} to help finish the {$project} by {$day}.";
}

// Example usage
echo generateSms("Sarah", "Webex Room 7", "Onboarding Guide", "Tuesday, August 6th");
?> ```


**Output:**

```text

Mr Sarah, you are invited to attend the webinar session at Webex Room 7 to help finish the Onboarding Guide by Tuesday, August 6th.
```

### 🔄 3. Using Associative Array and strtr() Template
Use a string template with custom keys and strtr() to dynamically fill in the values.

``` php code

<?php
$template = "Mr {@name}, you are invited to attend the webinar session at {@place} to help finish the {@project} by {@day}.";

$data = [
    '@name' => 'David',
    '@place' => 'Teams Room 2',
    '@project' => 'App Testing',
    '@day' => 'Wednesday, August 7th'
];

$message = strtr($template, $data);
echo $message;
?>

```
**Output:** 
```text
Mr David, you are invited to attend the webinar session at Teams Room 2 to help finish the App Testing by Wednesday, August 7th.
```

### 📤 4. Sending Bulk SMS (Looping Over Multiple Recipients)
Loop through a list of recipients and send each a personalized message.

``` php code
<?php
$recipients = [
    [
        'name' => 'Alice',
        'place' => 'Zoom',
        'project' => 'HR Policy Update',
        'day' => 'Thursday, August 8th'
    ],
    [
        'name' => 'Bob',
        'place' => 'Google Meet',
        'project' => 'Security Audit',
        'day' => 'Friday, August 9th'
    ]
];

$template = "Mr {@name}, you are invited to attend the webinar session at {@place} to help finish the {@project} by {@day}.";

foreach ($recipients as $person) {
    $message = strtr($template, [
        '@name' => $person['name'],
        '@place' => $person['place'],
        '@project' => $person['project'],
        '@day' => $person['day']
    ]);

    echo $message . PHP_EOL;

    // Optional: Integrate your SMS sending API here
    // sendSms($phoneNumber, $message);
}
?>
``` 

**Output:** 
```text
Mr Alice, you are invited to attend the webinar session at Zoom to help finish the HR Policy Update by Thursday, August 8th.
Mr Bob, you are invited to attend the webinar session at Google Meet to help finish the Security Audit by Friday, August 9th.
```

## ✉️ SMS Sending Integration

To actually send SMS messages, you'll need to connect your PHP code to an SMS service provider. Popular options include:

- [Twilio](https://www.twilio.com/)
- [Vonage (formerly Nexmo)](https://www.vonage.com/communications-apis/sms/)
- [Africa's Talking](https://africastalking.com/sms)
- [Plivo](https://www.plivo.com/sms/)

These platforms provide APIs that allow your application to send messages to phones worldwide.

Here’s a simple example using a fictional `sendSms()` function:

```php
<?php
sendSms("+1234567890", $message);
?> 
```

---
### 🛡️ Best Practices

- ✅ Sanitize and validate all input — especially from user forms or databases.
- ✅ Log SMS activity and errors for traceability.
- ✅ Store API credentials securely using environment variables.
- ✅ Adjust salutation (Mr, Ms, etc.) based on recipient data.
- ✅ Consider language localization for international audiences.
- ✅ Use cron jobs or queues for scheduled/batch messaging.

---

## ✍️ Author 

Developed by [**omichsam**](https://github.com/omichsam)

Feel free to fork, contribute, or adapt this for your SMS campaign system.
