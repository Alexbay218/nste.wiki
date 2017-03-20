# Creating syntax profiles:
In the same directory as the NSTE executable, create (if it does not exist) a `/profile/` folder and create a `<extension here>.ntheme` file (replace the `<extension here>` with the appropriate extension; cpp, h, java, etc.)

For each keyword, write:

   `<keyword here>:#000000,#ffffff`

Replace the `<keyword here>` with the appropriate keyword (public, static, var, int, double, etc.)
Replace the #000000 (which is the color in hex format of #rrggbb) with the desired text color, and replace #ffffff with the desired background color. 

If no custom background color is needed ommit the comma and #ffffff



Example:

    public:#00ffff
    int:#ff0000,#00ff00

# WIP!!