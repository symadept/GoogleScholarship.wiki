# Gotchas of Grow with Google via Udacity Apr'18
I am capturing anything that I can't store in mind, here...!
***

# Lesson 12 - Completing the UI
## Views & Viewgroups
### Views: 
1. Rectangles whose borders may/may not be visible on the screen

### Viewgroups
1. Viewgroups are interherited from View class, hence any Viewgroup is a View itself.
#### Framelayout
1. Child placed top left corner
1. Only one single item is displayed

#### Linearlayout
1. Orientational display filling the space nicely

#### Relative layout
1. Relative to parent - L/T/B/R
1. Relative to each other - as above 

#### Grid layout
1. Views fills up cells of Grid or spans multiple cells of the Grid

#### Constraint layout
##### Introduction
1. Viewgroups can be nested resulting into tons of possibilities of the View layouts.
1. But nesting may effect performance of rendering.
1. Hence, constraint layout is introduced

##### Definition
1. Constraint layout is similar to Relative layout where views are placed either **Relative-to-parent** or **One-another**.
1. But with constraints/restrictions on how each view can be **POSITIONED** or **SCALED**.
1. Allows to create pretty complicated layout.

## View Width & Height
1. WrapContent vs MatchParent
![](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/View%20Width:Height.png)

## Gravity vs Layout_gravity
1. NO-gravity by default is Left-aligned
1. Gravity=center makes the contents of the item aligned center
1. Layout_gravity aligns the control along with contents to given alignment setting
![Gravity vs Layout_gravity](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/Gravity_vs_layout_gravity.png)

## Padding vs Margin
1. Padding is the spacing around the contents within the container
1. Margin is the spacing around the container within the View/Viewgroup
1. Visually you can't make difference unless there is some background difference between container & contents and when the contents grow longer, they wrap differently
![](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/Padding%20vs%20Margin.png)

## View visibility
![](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/View%20visibility.png)

## Bias of the constraint

## Data Binding
1. Latest Android studio 2.1+ to support Data binding
1. Enable data binding `databinding.enabled=true` in app/build.gradle file
1. Surround the layout of the Activity/Fragment with **Layout** tag
1. Create <Activity/FragmentName>Binding instance
1. display the info from there
* Compared to **findviewById** vs **ButterKnife** vs **Data Binding**, **Data Binding** seems to be a winner with less statements and native android library. Worth checking Kotlin for further read.

## Responsive Design
1. Creating layout_land for landscape
1. Using includes to reuse the layouts by defining them into separate layout
1. **Note:** layout=layout_name for Data binding

## Resources
1. https://developer.android.com/training/constraint-layout/index.html

## Q1: 
`<ImageView
        app:srcCompat="@mipmap/ic_launcher"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="64dp"
        android:layout_marginTop="64dp"
        android:background="@color/colorPrimary" />`
![](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/View-Q1.png)
* Choose the number that corresponds to the correct rendering for the specified xml code. 
* **Ans:<1>**

## Q2:
![](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/Reference%20view%20Diagram.png)
1. Stretches the view within 2 views
![](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/Stretches%20the%20view%20horizontally%20limited%20by%20the%202%20views.png)
1. Centers the view within 2 views
![](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/Centers%20view%20within%202%20side%20views.png)

## Q3:
`Which Hierarchy view will perform better` **Ans: <1/A>**
![](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/Q3_Heirarchy%20View.png)
1. Heirarchy with flat views
1. Heirarchy with multiple nested views

## Q4:
`Which Components would require Accessibility - setContentDescription`
1. Logo Imageview - **Require**
1. Feedback label - **NOT** Required since the label itself has text that can be read
1. Input Textedit - **NOT** Required same as label
1. Text button - **NOT** Required same as label
1. Image button - **Require**


## Android:text vs Tools:text
1. Tools:text will show the fake data only in design but in runtime it won't show the faked data
1. Recommended to use Tools:text always instead of Android:text

# Lesson 13 - Polishing the UI
## SP vs DP vs DIP
1. SP: Scale independent pixels - Stays same physical size across different resolutions

### Size vs Density
![](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/Screen%20Density.png)
#### Density: 
1. #Pixels in the Physical area of the screen measured in Dots/Inch (DPI)
1. 5 Density buckets exists in Android:
| mdpi ~160dpi | hdpi ~240dpi | xhdpi ~320dpi | xxhdpi ~480dpi | xxxhdpi ~640dpi |

#### dp: Density Independent Pixels 
1. Same physical size across resolutions/Densities

## Multiscreen support
![](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/Multiscreen%20support%20attributes.png)
### Smallest Width Qualifier: Directory Structure
![](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/Small%20Width%20Qualifier%20-%20Directory%20structure.png)
#### Choice of Directory w.r.t the above Directory structure
![](https://github.com/symadept/GoogleScholarship/blob/develop/Resources/images/Choice%20of%20Directories%20for%20Screen%20size.png)






## My questions:
### What is Activity vs AppCompatActivity vs FragmentActivity?

### Java generics

### Java Closures

### Services

### Broadcast Listeners

### Sticky intent

### Constraint layout

### Android O Notifications

