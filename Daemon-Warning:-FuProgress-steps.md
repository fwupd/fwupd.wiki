You're here because you saw some debug output like this:

    09:58:00:0915 FuProgress           raw timing data was { 0.002, 21.413, 0.595 } -- steps were set as [ 10 80 10 ] but should have been [ 1 97 2 ] at ../plugins/foo/fu-foo-device.c:3172    
    09:58:00:0915 FuProgress           Please see <this URL>

Please check if the issue is already fixed in the master branch (look for `FU_PROGRESS_FLAG_GUESSED`, if present it's *not* fixed). Then please open a GitHub issue with the red text. Bonus points for a pull request like https://github.com/fwupd/fwupd/commit/9a2a4a211acdd940c9917fe9d738da05ff699a2e. Thanks!