Welcome to the FABRevealMenu-master wiki!

#FABRevealMenu
***
An simple general purpose UI library to create custom user defied menu in modern way with your favourite Floating action button. It incorporates lollipop circular reveal view with cool animations somewhat inspired from google material design guideline <https://material.google.com/components/buttons-floating-action-button.html#buttons-floating-action-button-transitions>
***
##Features
 * Easy integration
 * Easy customisation
 * Simply binds menu resources
 * Allows to add dynamic items
 * Allows own custom view instead of menu

***

##Demo
* Horizontal Menu

![demo_horizontal](http://i.imgur.com/5bvlWoM.gif)

* Vertical Menu

![demo_horizontal](http://i.imgur.com/ZNl4FB2.gif)

* Custom view in Menu

![demo_horizontal](http://i.imgur.com/IJIPWCJ.gif)


***
##How to integrate
1. Using gradle library dependency:

  ````compile 'com.hlab.fabrevealmenu:fab-reveal-menu:1.0.0'````

  **OR**

2. Using gradle module dependency:

  ````compile project(':fabrevealmenu')````

***
##How to use
* By xml

Add namespace in layout like: 

    xmlns:app="http://schemas.android.com/apk/res-auto"

Use FABRevealMenu in xml layout like:

    <com.hlab.fabrevealmenu.view.FABRevealMenu
        android:id="@+id/fabMenu"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_centerInParent="true"
        app:animateItems="true/false"
        app:menuBackgroundColor="@colorRes"
        app:menuDirection="left/top/right/bottom"
        app:menuRes="@menuRes"
        app:menuTitleTextColor="@colorRes"
        app:showOverlay="true/false"
        app:showTitle="true/false"
        app:overlayBackground="@colorRes"/>
    


* By Code

All attributes can also be set/altered by below methods:

````
    setMenu(@MenuRes) // set R.menu resourece
    setMenuItems(ArrayList<FABMenuItem>) // set custom menu items
    setOverlayBackground(@ColorRes) // change default overlay background color 
    setMenuBackground(@ColorRes) // change menu background color 
    setShowOverlay(boolean) // change overlay visibility : be careful to use this
    setTitleVisible(boolean) // set menu item title visibility
    setMenuTitleTextColor(@ColorRes) // change menu item text color
    setMenuDirection(Direction) // change menu direction when showed : place FAB on screen properly to change directions

````

* Set custom view

You can inflate custom view by two ways

1. **app:menuCustomView="@layoutRes"** // you can get custom view object by calling getCustomView() on fabRevealMenu instance

2. **setCustomView(View)**

***

## Thanks to

1. ArcAnimator <https://github.com/asyl/ArcAnimator>
2. CircularReveal <https://github.com/ozodrukh/CircularReveal>

## More is coming, Enjoy and post issues/suggestion if you love to use this 👍 