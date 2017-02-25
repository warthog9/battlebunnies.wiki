Welcome to the battlebunnies wiki!

I'm going to use this for random notes that I don't necessarily want as part of the main repo, so consider this a general scratch pad.

# Code Samples

## Larson Scanner on Ears

    import machine
    import pca9685
    import time
    
    #
    # General global definitions go here
    #
    
    pin0 = machine.Pin(0,machine.Pin.OUT)
    pin2 = machine.Pin(2,machine.Pin.OUT)
    i2c = machine.I2C(-1, machine.Pin(14), machine.Pin(4))
    pca = pca9685.PCA9685(i2c)
    
    pca.freq(240)
    
    # if you have a v0.90 bunny, battle is on GPIO16
    #   HOWEVER, GPIO16 is basically unusable as it's only
    #   (apparently) intended to be used for weird deep
    #   sleep applications.  Why it's a generic GPIO
    #   I'll never know.  This means that on v0.90
    #   bunnies, the battle button, litterally, does nothing
    #   that I know of
    # If you have a bunny > v0.90, battle is on GPIO15
    #   This means your battle button actually works
    battleGPIO=15
    magicGPIO=13
    
    battlebtn = machine.Pin(battleGPIO, machine.Pin.IN)
    magicbtn = machine.Pin(magicGPIO, machine.Pin.IN, machine.Pin.PULL_UP)
    
    def clearleds():
        for x in range(0, 10):
            pca.duty(x,0)
    
    def larsonscanner():
        ledstart=0
        ledend=10
        duty=32
    
        for x in range(ledstart, ledend, 1):
            clearleds()
            print("Larson Up: %s" % (x) )
    
            if( x >= 2 ):
                pca.duty(x-2, duty)
            if( x >= 1):
                pca.duty(x-1, duty^2)
            pca.duty(x, duty^4)
            if( x <= (ledend - 1)):
                pca.duty(x+1, duty^2)
            if( x <= (ledend + 2) ):
                pca.duty(x+2, duty)
            #print("Waiting on battle button Value: %s" % (magicbtn.value()))
            #while( magicbtn.value() == 0):
            #    time.sleep(0.1)
            time.sleep(5)
    
        for x in range(ledend, ledstart, -1):
            clearleds()
            print("Larson Down: %s" % (x) )
    
            if( x >= 2 ):
                pca.duty(x-2, duty)
            if( x >= 1):
                pca.duty(x-1, duty^2)
            if( x >= 0 ):
                pca.duty(x, duty^4)
            if( x <= (ledend - 1)):
                pca.duty(x+1, duty^2)
            if( x <= (ledend + 2) ):
                pca.duty(x+2, duty)
            #print("Waiting on battle button Value: %s" % (battlebtn.value()))
            #while( magicbtn.value() == 0):
            #    time.sleep(0.1)
            time.sleep(5)
    
    while(1):
    #    for y in range(0, 768, 5):
    #        for x in range(0,10):
    #            pca.duty(x, y)
    #        print("Duty: %s" % (y) )
    #        time.sleep(0.01)
    #
    #    for y in range(768, 0, -5):
    #        for x in range(0,10):
    #            pca.duty(x, y)
    #        print("Duty: %s" % (y) )
    #        time.sleep(0.01)
    
        larsonscanner()
        while( magicbtn.value() == 0):
            print("Waiting on magic button Value: %s" % (battlebtn.value()))
            time.sleep(0.5)