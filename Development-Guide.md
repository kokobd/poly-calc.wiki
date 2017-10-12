For developers:

1. To add a new command, add another implementation of the `Command` abstract class,
then register your implementation in `Executor`'s private `config` method.
2. To add a new binary operator, add another implementation of the `BiOperator` abstract class,
then register your implementation in `BiOperator`'s `defaultOperators` static field.
3. To change the evaluator implementation, create your own implementation of `Evaluator`,
then register your implementation in `Executor`'s private `config` method.