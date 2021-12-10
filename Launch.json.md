Please change `deviceId: android` with your android deviceId. For example you can run command `flutter devices` to know deviceId of your android device. Use second information, for example `emulator-5554`.
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "[Stag] Xenshop",
            "request": "launch",
            "type": "dart",
            "program": "lib/main.dart",
            "args": [
                "--flavor",
                "staging",
                "--dart-define",
                "FLAVOR_TYPE=staging",
            ]
        },
        {
            "name": "[Prev] Xenshop",
            "request": "launch",
            "type": "dart",
            "program": "lib/main.dart",
            "args": [
                "--flavor",
                "preview",
                "--dart-define",
                "FLAVOR_TYPE=preview",
            ]
        },
        {
            "name": "[Prod] Xenshop",
            "request": "launch",
            "type": "dart",
            "program": "lib/main.dart",
            "args": [
                "--flavor",
                "production",
                "--release",
                "--dart-define",
                "FLAVOR_TYPE=production",
            ]
        },
        {
	    "name": "Android Staging",
	    "request": "launch",
	    "type": "dart",
	    "deviceId": "android",
            "program": "lib/main.dart",
            "args": [
                "--flavor",
                "staging",
                "--dart-define",
                "FLAVOR_TYPE=staging",
            ]
        },
        {
	    "name": "Android Preview",
	    "request": "launch",
	    "type": "dart",
	    "deviceId": "android",
            "program": "lib/main.dart",
            "args": [
                "--flavor",
                "preview",
                "--dart-define",
                "FLAVOR_TYPE=preview",
            ]
	},
        {
	    "name": "Android Production",
	    "request": "launch",
	    "type": "dart",
	    "deviceId": "android",
            "program": "lib/main.dart",
            "args": [
                "--flavor",
                "production",
                "--release",
                "--dart-define",
                "FLAVOR_TYPE=production",
            ]
	},
	{
	    "name": "iPhone Staging",
	    "request": "launch",
	    "type": "dart",
	    "deviceId": "iphone",
            "program": "lib/main.dart",
            "args": [
                "--flavor",
                "staging",
                "--dart-define",
                "FLAVOR_TYPE=staging",
            ]
	},
        {
	    "name": "iPhone Preview",
	    "request": "launch",
	    "type": "dart",
	    "deviceId": "iphone",
            "program": "lib/main.dart",
            "args": [
                "--flavor",
                "preview",
                "--dart-define",
                "FLAVOR_TYPE=preview",
            ]
	},
        {
            "name": "Web Xenshop Staging",
            "request": "launch",
            "type": "dart",
            "deviceId": "chrome",
            "program": "lib/main.dart",
            "args": [
                "--flavor",
                "staging",
                "--dart-define",
                "FLAVOR_TYPE=staging",
            ]
        },
        {
            "name": "Web Xenshop Preview",
            "request": "launch",
            "type": "dart",
            "deviceId": "chrome",
            "program": "lib/main.dart",
            "args": [
                "--flavor",
                "preview",
                "--dart-define",
                "FLAVOR_TYPE=preview",
            ]
        },
        {
            "name": "Web Xenshop",
            "request": "launch",
            "type": "dart",
            "deviceId": "chrome",
            "program": "lib/main.dart",
            "args": [
                "--flavor",
                "production",
                "--release",
                "--dart-define",
                "FLAVOR_TYPE=production",
            ]
        },
    ],
    "compounds": [
	{
			"name": "Mobile Staging",
			"configurations": ["Android Staging", "iPhone Staging"],
	},
        {
			"name": "Mobile Preview",
			"configurations": ["Android Preview", "iPhone Preview"],
	},
        {
			"name": "All Platform Staging",
			"configurations": ["Android Staging", "iPhone Staging", "Web Xenshop Staging"],
	},
        {
			"name": "All Platform Preview",
			"configurations": ["Android Preview", "iPhone Preview", "Web Xenshop Preview"],
	}
    ]
}
```