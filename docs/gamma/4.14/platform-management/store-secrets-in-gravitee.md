# Verify and troubleshoot the key encryption key

### Verify the secrets encryption key

After you configure the key, restart the Management API and confirm that it starts without any warning or error about the secrets encryption key.

### Troubleshoot a missing or wrong key

The Management API always starts, even when the secrets encryption key is missing or wrong. Only secret operations fail. The Management API log reports the condition.

| Condition | Effect on secret operations |
|:--|:--|
| Key not set | Creating or updating a secret fails. |
| Key isn't valid base64, or has the wrong length | Secret calls fail. |
| Key differs from the one that wrapped an organization's data key | Only that organization's secret calls fail. While any stored data key doesn't match, no new data key is created for any organization, so secrets can't be set up for other organizations either. |

{% hint style="warning" %}
If you enable DEBUG logging on the MongoDB driver, the driver writes whole commands to the logs, including encrypted secret values.
{% endhint %}
