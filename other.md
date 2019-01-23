            annotation                    : 'javax.annotation:jsr250-api:1.0',
            multidex                      : 'com.android.support:multidex:1.0.2',
            gson                          : "com.google.code.gson:gson:2.7",
            ddcomponent                   : 'com.luojilab.ddcomponent:componentlib:1.3.0',
            ddcomponentCompiler           : 'com.luojilab.ddcomponent:router-anno-compiler:1.0.0'

            // ------------- sdk ---------------
            umengAnalytics                : "com.umeng.analytics:analytics:6.0.1",

            // ------------- test  -------------
            junit                         : 'junit:junit:4.12',
            truth                         : 'com.google.truth:truth:0.29',
            robolectric                   : 'org.robolectric:robolectric:3.1.2',
            runner                        : 'com.android.support.test:runner:1.0.1',
            espressoCore                  : "com.android.support.test.espresso:espresso-core:${depsVersion.espressoSdkVersion}",
            espressoContrib               : ("com.android.support.test.espresso:espresso-contrib:${depsVersion.espressoSdkVersion}"),
            espressoIntents               : "com.android.support.test.espresso:espresso-intents:${depsVersion.espressoSdkVersion}",
            mockitoCore                   : "org.mockito:mockito-core:1.+",
            androidJUnitRunner            : "android.support.test.runner.AndroidJUnitRunner",

            // ------------- debug ----------------
            timber                        : "com.jakewharton.timber:timber:4.5.1",
            logger                        : 'com.orhanobut:logger:1.15',
            hugo                          : 'com.jakewharton.hugo:hugo-plugin:1.2.1',
            canaryDebug                   : "com.squareup.leakcanary:leakcanary-android:1.4-beta2",
            canaryRelease                 : "com.squareup.leakcanary:leakcanary-android-no-op:1.4-beta2",
            leakcanaryAndroid             : 'com.squareup.leakcanary:leakcanary-android:1.5',
            leakcanaryAndroidNoOp         : 'com.squareup.leakcanary:leakcanary-android-no-op:1.5',

            //arch
            lifecycleExtensions           : "android.arch.lifecycle:extensions:${depsVersion.lifecycleVersion}",
            lifecycleViewmodel            : "android.arch.lifecycle:viewmodel:${depsVersion.lifecycleVersion}",
            lifecycleLivedata             : "android.arch.lifecycle:livedata:${depsVersion.lifecycleVersion}",
            lifecycleCompiler             : "android.arch.lifecycle:compiler:${depsVersion.lifecycleVersion}",
            lifecycleCommon               : "android.arch.lifecycle:common-java8:${depsVersion.lifecycleVersion}",

            //socket
            socketIO                     : 'io.socket:socket.io-client:1.0.0',