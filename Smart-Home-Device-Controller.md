Question:Smart Home Device Controller

Build a simple system to control different smart home devices using a common interface.

1. Create the Interface: SmartDevice

• Abstract methods:
	• void turnOn()
	• void turnOff()
	• String getStatus()
• Default method:
	• default void reset() — prints "Resetting device to factory defaults..." and then calls turnOff().

2. Create Two Implementing Classes

• SmartLight

	• Fields: private boolean isOn, private int brightness (0 to 100)
	• Constructor: Initializes isOn to false and brightness to 50.

	• Additional method: void setBrightness(int level) (updates brightness if level is between 0 and 100).

	• Interface methods: Implement turnOn(), turnOff(), and getStatus() (e.g., returns "Light is ON at 80% brightness" or "Light is OFF").

• SmartThermostat

	• Fields: private boolean isOn, private double temperature

	• Constructor: Initializes isOn to false and temperature to 22.0.
	• Additional method: void setTemperature(double temp) (updates temperature).

	• Interface methods: Implement turnOn(), turnOff(), and getStatus() (e.g., returns "Thermostat is ON, set to 24.5°C" or "Thermostat is OFF").


3. Test in a Main Class


• Create objects and print every details

• Call reset() on one of the devices and print its updated status.

Code:SmartDevice
package usermanagement;

public interface SmartDevice {
	//1)abstract method
	void turnOn();
	
	void turnOff();
	
	String getStatus();
	
	//2)Default method
	default void reset() {
		System.out.println("Resetting device to factory defaults..");
		turnOff();
	}

}


SmartLight
package usermanagement;

public class SmartLight implements SmartDevice {
	private boolean isOn;
	private int brightness;
	
	SmartLight(){
		isOn=false;
		brightness=50;
	}
	public void setBrightness(int level) {
		if(level>=0 && level<=100) {
			brightness=level;
		}
	}
	
	public void turnOn() {
		isOn=true; 
	}
	public void turnOff() {
		isOn=false;
	}
	public String getStatus() {
		if(isOn) {
			return "Light is ON at " + brightness + "% brightness";
		}else {
			return "Light is OFF";
		}
	}
}

SmartThermostat
package usermanagement;

public class SmartThermostat implements SmartDevice {
	private boolean isOn;
	private double temperature;
	
	SmartThermostat(){
		isOn=false;
		temperature=22.0;
	}
	public void setTemperature(double temp) {
		temperature=temp;
	}
	
	public void turnOn() {
		isOn=true;
	}
	public void turnOff() {
		isOn=false;
	}
	public String getStatus() {
		if(isOn) {
			return "Thermostat is ON,set to "+temperature+"C";
		}else {
			return "Thermostat is OFF";
		}
		
	}

}

Main
package usermanagement;

public class Main {

    public static void main(String[] args) {

        SmartLight light = new SmartLight();

        SmartThermostat thermostat = new SmartThermostat();

        // Smart Light
        light.turnOn();
        light.setBrightness(80);

        System.out.println("Smart Light Details:");
        System.out.println(light.getStatus());

        // Smart Thermostat
        thermostat.turnOn();
        thermostat.setTemperature(20.0);

        System.out.println("\nSmart Thermostat Details:");
        System.out.println(thermostat.getStatus());

        // Reset Smart Light
        System.out.println("\nReset Smart Light:");
        light.reset();

        System.out.println("Updated Status: " + light.getStatus());
   
        
        
        SmartDevice[] products=new SmartDevice[3];
        products[0]=new SmartLight();
        products[1]=new SmartThermostat();
        products[2]=new SmartLight();
        for(int i=0;i<products.length;i++) {
        	products[i].turnOn();
        	System.out.println("Product"+(i+1));
        	System.out.println(products[i].getStatus());
        }
        
        
     }
}
