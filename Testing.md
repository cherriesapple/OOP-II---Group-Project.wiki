# Testing

## How to run

```bash
cd comp3607
mvn test                              # full suite
mvn test -Dtest=ReportDataAggregatorTest   # one class
mvn test jacoco:report                # coverage report