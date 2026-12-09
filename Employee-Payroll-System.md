Question: Employee Payroll System
Build a payroll calculator for a company that has different types of employees with shared base details but different salary calculations.

1. Create the Abstract Class: Employee
• Fields: protected String name, protected int id
• Constructor: Accepts name and id to initialize the fields.
• Abstract method: public abstract double calculateSalary();
• Concrete method: public void displayDetails() — prints the employee's ID, name, and calculated salary (by calling calculateSalary() inside this method).

2. Create Two Subclasses
• FullTimeEmployee (extends Employee)
• Fields: private double monthlySalary, private double bonus
• Constructor: Accepts name, id, monthlySalary, and bonus (use super(...) to pass name and id to the parent constructor).
• Override calculateSalary(): Returns monthlySalary + bonus.
• ContractEmployee (extends Employee)
• Fields: private double hourlyRate, private int hoursWorked
• Constructor: Accepts name, id, hourlyRate, and hoursWorked.
• Override calculateSalary(): Returns hourlyRate * hoursWorked.

3. Test in a Main Class
• Create one FullTimeEmployee and one ContractEmployee (store them using Employee references).
• Call displayDetails() on both objects to verify that the shared concrete method automatically uses each subclass's specific salary calculation.

Code:Employee
package usermanagement;

public abstract class Employee1 {
	protected String name;
	protected int id;
	Employee1(String name,int id){
		this.name=name;
		this.id=id;
	}
		public abstract double calculateSalary();
	public void displayDetails() {
		System.out.println("Employee name:"+name);
		System.out.println("Employee id:"+id);
		System.out.println("Salary:"+calculateSalary());
		
		
	}
}
FullTimeEmployee
package usermanagement;

public class FullTimeEmployee extends Employee1 {
	private double monthlySalary;
	private double bonus;
	FullTimeEmployee(String name,int id,double monthlySalary,double bonus){
		super(name,id);
		this.monthlySalary=monthlySalary;
		this.bonus=bonus;
	}
	@Override
	public double calculateSalary() {
		// TODO Auto-generated method stub
		return monthlySalary+bonus;
	}
		
}
ContractEmployee
package usermanagement;

public class ContractEmployee extends Employee1{
	private double hourlyRate;
	private int hoursWorked;
	ContractEmployee(String name,int id,double hourlyRate,int hoursWorked){
		super(name,id);
		this.hourlyRate=hourlyRate;
		this.hoursWorked=hoursWorked;
	}
	@Override
	public double calculateSalary() {
		// TODO Auto-generated method stub
		return hourlyRate+hoursWorked;
		
	}
}
Main
package usermanagement;

public class Main1 {
	
	public static void main(String[] args) {
		Employee1 e1=new FullTimeEmployee("Aakanksha",101,2200,12);
		Employee1 e2=new ContractEmployee("Saraswati",102,2300,13);
		e1.displayDetails();
		e2.displayDetails();	
		}

}
