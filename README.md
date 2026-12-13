<div align="center">

# C# Testing Lab · MSTest and NUnit

![C#](https://img.shields.io/badge/C%23-6741A7?style=flat-square) ![MSTest](https://img.shields.io/badge/MSTest-343F50?style=flat-square) ![NUnit](https://img.shields.io/badge/NUnit-485767?style=flat-square)

**Compare two test frameworks by expressing the same rules for calculations, reservation cancellation and library accounts.**

[Solution](Development/DevelopmentProj/DevelopmentProj.sln) · [NUnit examples](Development/DevelopmentProj2.UnitTests/CalculatorTests_NUNIT.cs) · [MSTest examples](Development/DevelopmentProj2.UnitTests/CalculatorTests_MSTEST.cs)

</div>

## Start with a business rule

The [reservation model](Development/DevelopmentProj3/Reservation.cs) checks whether the person cancelling is an administrator or the original creator. Both test suites give you a way to explore the same decision.

| Who tries to cancel? | Expected result |
| --- | --- |
| Administrator | Allowed |
| The user who made the reservation | Allowed |
| Another user with no admin role | Denied |

Compare [the MSTest suite](Development/DevelopmentProj3.UnitTests/ReservationTests_MSTEST.cs) with [the NUnit suite](Development/DevelopmentProj3.UnitTests/ReservationTests_Nunit.cs). Look at how each test sets up the user before calling `CanBeCancelledBy`.

## Run the tests

1. Open [DevelopmentProj.sln](Development/DevelopmentProj/DevelopmentProj.sln) in Visual Studio with the .NET desktop workload and the .NET Framework 4.7.2 targeting pack.
2. Restore NuGet packages and build the solution.
3. Open **Test → Test Explorer**. Filter by `CalculatorTests` and run the arithmetic examples first. The NUnit cases include `10 + 2 = 12` and `10 + 3 = 13`.
4. Switch to the reservation tests and compare the results with the table above.

## Further reading

- [Math utilities](Development/DevelopmentProj2.UnitTests/MathUtilsTests.cs) cover a larger set of inputs and boundary conditions.
- [Library logic](Library/Library/LibraryAccount.cs) and [library tests](Library/Library-UnitTest/) are a separate exercise outside the main solution. Check data-source paths before running cases that use external spreadsheets.
