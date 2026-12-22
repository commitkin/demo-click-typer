# Click and Typer

[Commitkin](https://www.commitkin.com) runs downstream tests on library changes. This independent replay pairs [Click #1489](https://github.com/pallets/click/pull/1489) with [Typer’s help regression test](https://github.com/fastapi/typer/pull/1278). Neither project sponsors this demonstration.

The default branch contains Click’s packaging inputs, license, changelog and affected test module from 4271fe283dc9365563aebb369ada8d20eee015a8. The comparison branch applies the original change from d8763b93021c416549b5f8b4b5497234619410db. Both build as 8.2.0.dev0. See the [Typer demo](https://github.com/commitkin/demo-typer-click) for test selection and dependency pins.
