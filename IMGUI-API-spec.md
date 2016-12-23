# IMGUI API spec v0.1

# Idioms

- control: control is *generated* by a control call. If you no longer calls it, it no long exists.
- id: Every control has an unique id.
- GUI: A class containing all un-layout control methods.
- GUILayout: A class containing all layout control methods.
- control category:
    stateful: controls that can react to user operations, such as `GUI(Layout).Button`, `GUI(Layout).Toggle`, ...
    static: controls that don't react to user operations, such as `GUI(Layout).Label`, `GUI(Layout).Image`, ...
- container: methods that can group some control together in the aspect of location, size or just logically, such as GUILayout.BeginHorizontal/EndHorizontal. They are usually in pair.
- layout option: options that affect the size and location of controls and containers.

# Controls

## fixed positioning

    class GUI
    {
        public static bool Button(Rect rect, string text, string id)

        public static void Label(Rect rect, string text, string id)

        public static void Label(Rect rect, Content content, string id)

        public static void Box(Rect rect, Content content, string id)

        public static bool Toggle(Rect rect, bool value, string id)

        public static bool HoverButton(Rect rect, string text, string id)

        public static double Slider(Rect rect, double value, double minValue, double maxValue, string id)

        public static double VSlider(Rect rect, double value, double minValue, double maxValue, string id)

        public static bool ToggleButton(Rect rect, string text, bool value, string id);

        public static bool PolygonButton(Rect rect, IReadOnlyList<Point> points, Rect textRect, string text, string id)

        public static void Image(Rect rect, string filePath, string id)
    }

## grid layouted

    class GUILayout
    {
        public static bool Button(string textWithPossibleId, params LayoutOption[] options)

        public static bool Button(string text, string id, params LayoutOption[] options)

        public static void Label(string textWithPossibleId, params LayoutOption[] options)

        public static void Label(string text, string id, params LayoutOption[] options)

        public static bool Toggle(string textWithPossibleId, bool value, params LayoutOption[] options)

        public static bool Toggle(string text, bool value, string id, params LayoutOption[] options)

        public static bool Toggle(bool value, string id, params LayoutOption[] options)

        public static bool HoverButton(string textWithPossibleId, params LayoutOption[] options)

        public static bool HoverButton(string text, string id, params LayoutOption[] options)

        public static double Slider(Size size, double value, double minValue, double maxValue, string id, params LayoutOption[] options)

        public static double VSlider(Size size, double value, double minValue, double maxValue, string id, params LayoutOption[] options)

        public static bool ToggleButton(string textWithPossibleId, bool value, params LayoutOption[] options)

        public static bool PolygonButton(IReadOnlyList<Point> points, Rect textRect, string textWithPossibleId, params LayoutOption[] options)

        public static void Image(string imageFilePathWithPossibleId, params LayoutOption[] options)


        #region container

        public static void BeginHorizontal(params LayoutOption[] options)

        public static void EndHorizontal()

        public static void BeginVertical(params LayoutOption[] options)

        public static void EndVertical()

        public static LayoutOption Width(double width)

        public static LayoutOption Height(double height)

        public static LayoutOption ExpandWidth(bool expand)

        public static LayoutOption ExpandHeight(bool expand)

        public static LayoutOption StretchWidth(int factor)

        public static LayoutOption StretchHeight(int factor)

        #endregion

        
        #region helper

        public static void Space(double pixels)

        public static void FlexibleSpace()

        #endregion
    }