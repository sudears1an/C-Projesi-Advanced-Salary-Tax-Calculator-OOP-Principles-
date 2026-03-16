# C-Projesi-Advanced-Salary-Tax-Calculator-OOP-Principles-
using System;

namespace ErasmusProject
{
    // Base class demonstrating Inheritance
    public abstract class Employee
    {
        public string Name { get; set; }
        public double BaseSalary { get; set; }

        public abstract double CalculateNetSalary();
    }

    // Specialized class for Engineering staff
    public class Engineer : Employee
    {
        private const double TaxRate = 0.15; // Encapsulation of logic

        public override double CalculateNetSalary()
        {
            [cite_start]// Demonstrating analytical problem solving [cite: 12]
            return BaseSalary - (BaseSalary * TaxRate);
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Engineer sude = new Engineer { Name = "Sude Arslan", BaseSalary = 5000 };
            Console.WriteLine($"{sude.Name}'s Net Salary: {sude.CalculateNetSalary()}");
        }
    }
}
