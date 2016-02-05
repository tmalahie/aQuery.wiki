# How to use

## General case

To work with aQuery, you just have to make your activities inherit from `$Activity` class :
```java
package com.your.packagename;

import android.os.Bundle;

import aquery.com.aquery.$Activity;

public class MainActivity extends $Activity {
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        // You can use aQuery stuff here !
    }
}
```

That's it ! You can start developing.

If you are working with fragments, aQuery also provides classes `$FragmentActivity` and `$Fragment` that you can inherit from :
```java
package com.your.packagename;

import android.os.Bundle;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;

import aquery.com.aquery.$Fragment;

public class MainFragment extends $Fragment {
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        return inflater.inflate(R.layout.fragment_main, container, false);
    }

    @Override
    public void onActivityCreated(Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);
        // Start using aQuery here
    }
}
```

## Special cases

If, for some reason, you don't want to make your Activity inherit from `$Activity` (for example, is it's already inheriting something else), no problem ! Just re-implement the `$` methods yourself :
```java
package com.your.packagename;

import android.app.Activity;
import android.view.View;
import android.view.ViewGroup;

import java.util.List;

public class MainActivity extends Activity {
    private $Constructors aqFactory = new $Constructors(this);

    protected static class $ extends $Utils {
        public $(Activity ctx) {
            super(ctx);
        }
    }

    protected $ $ = new $(this);

    protected AQuery $() {
        return aqFactory.$();
    }
    protected AQuery $(AQuery q) {
        return q;
    }

    protected AQuery $(String selector) {
        return aqFactory.$(selector);
    }
    protected AQuery $(Runnable r) {
        return aqFactory.$(r);
    }
    protected AQuery $(View element) {
        return aqFactory.$(element);
    }
    protected AQuery $(List<View> views) {
        return aqFactory.$(views);
    }
    protected AQuery $(String xml, AQuery parent) {
        return aqFactory.$(xml, parent);
    }
    protected AQuery $(String xml, View parent) {
        return aqFactory.$(xml, parent);
    }
    protected AQuery $(int resource, AQuery parent) {
        return aqFactory.$(resource, parent);
    }
    protected AQuery $(int resource, ViewGroup parent) {
        return aqFactory.$(resource, parent);
    }

    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        $.content(R.layout.activity_main);
        // You can start working with aQuery
    }
}
```

And same thing if encounter the problem with a Fragment :

```java
package com.your.packagename;

import android.app.Fragment;
import android.os.Bundle;
import android.view.View;
import android.view.ViewGroup;

import java.util.List;

public class MainFragment extends Fragment {
    private $FConstructors aqFactory = new $FConstructors(this);

    protected static class $ extends $FUtils {
        public $(Fragment ctx) {
            super(ctx);
        }
    }

    @Override
    public void onActivityCreated(Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);
        aqFactory.initActivity();
        $.initActivity();
    }

    protected $ $ = new $(this); // The object containing all useful functions

    protected AQuery $() {
        return aqFactory.$();
    }
    protected AQuery $(AQuery q) {
        return q;
    }
    protected AQuery $(String selector) {
        return aqFactory.$(selector);
    }
    protected AQuery $(Runnable r) {
        return aqFactory.$(r);
    }
    protected AQuery $(View element) {
        return aqFactory.$(element);
    }
    protected AQuery $(List<View> views) {
        return aqFactory.$(views);
    }
    protected AQuery $(String xml, AQuery parent) {
        return aqFactory.$(xml, parent);
    }
    protected AQuery $(String xml, View parent) {
        return aqFactory.$(xml, parent);
    }
    protected AQuery $(int resource, AQuery parent) {
        return aqFactory.$(resource, parent);
    }
    protected AQuery $(int resource, ViewGroup parent) {
        return aqFactory.$(resource, parent);
    }
	
	
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        return inflater.inflate(R.layout.fragment_main, container, false);
    }

    @Override
    public void onActivityCreated(Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);
        // Start using aQuery here
    }
}
```

For more details on what you can do with aQuery, download the [Demo examples](http://timothe.malahieude.net/projects/aQuery/aQuery-demo.zip) and look how it works.