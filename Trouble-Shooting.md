# Linking RN Libraries to iOS

In root project folder:
1. Run `yarn add (your lib here)`
2. Run `react-native link (your lib here)` 

In `/ios` folder:

3. Run `pod install`

In Xcode:

4. Clean and Build your Project
    1. Go to: Menu Bar → Product → Clean
    2. Build Project

Done!