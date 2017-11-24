# HCI Project - EyeTracker

#  Introduction : 

Pointing with a finger towards a screen is frustrating. It is tiring to raise an arm for a long time and the results are far from being very accurate. Therefore tracking the eye movements could be a good alternative to point objects directly for it is less tiring. However it is difficult to fixate a region for a long time and unconscious eye movements can happen and skew the results. 

Objective : Find a solution to be accurate in pointing objects with the eyes all in taking in account unconscious eye movements that can occur 

# Method : 
To improve the accuracy of an eye tracking we decompose our interface into Voronoi regions corresponding to the locations of the widgets. Thus a widget is activated as soon as the gaze is in its Voronoi region.

Steps of implementation : 
* Create the User Interface composed of widgets 
* Compute the Voronoi Diagram of the widgets of this UI
* Use an Eye Tracker to obtain the coordinates of the gaze
* Highlight the Voronoi region corresponding to these coordinates : 
* Activate the widget corresponding to this region

Remarks : At a first approach we will interpolate the widgets by their center as we use large and very distant buttons. 
At a second approach whether we will implement the four coordinates of every widget and activate a widget if one of the four regions is highlighted, whether we will use a Voronoi diagram for rectangles

# Experiments and Results 

# Conclusion 
