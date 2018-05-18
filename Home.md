# Presetting

1. You should display full screen when you playing asphalt.
2. You should use concentrate mode Option - Sound&Display
   In first line, there are 4 mode, action, concentration, ...
   then select concentration.
3. I use python3-tensorflow default.
   but when I learn, I use python2-tensorflow.

# Usage for learned Selfdriver

1. Download
2. Excute Asphalt8 and go into game stanby state
3. Excute self_driver.py and Enter when string demanding to input appear
4. go Asphalt8 using Alt+Tab and resume game

# Usage for learning

1. Download
2. Excute Asphalt8 and go into game stanby state
3. Excute get_data.py and input data name, then this program collect screen
   When you finish playing, press key '0' in upper line not in keypad
4. Then return to get_data.py, and Enter.
   So you get your playing data.
5. Excute img_process.py and input data name or Just enter if you want to use all data.
6. Excute data_normalization.py and input data name or Just enter if you want to use all data.
7. Excute learning.ipynb and learn using jupyter-notebook
8. Lastly, use saved model.