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







## My questions:
### What is Activity vs AppCompatActivity vs FragmentActivity?

### Java generics

### Java Closures

### Services

### Broadcast Listeners

### Sticky intent

### Constraint layout

### Android O Notifications

