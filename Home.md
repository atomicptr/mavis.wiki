# mavis documentation

## Simple example

    mavis::describe("+", [](auto &suite) {
        suite.it("can add 2 + 2", [](auto &spec) {
            spec.expect_equals(4, 2 + 2);
        });

        suite.it("can add other numbers as well", [](auto &spec) {
            spec.expect_equals(5, 2 + 3);
            spec.expect_equals(6, 3 + 3);
        });
    });

## Different kinds of expect

    spec.expect_equals(2, 2);
    spec.expect_true(3 > 2);
    spec.expect_false(-1 > 3);
    spec.expect_not_null(&spec);

## Reset values before each spec

    mavis::describe("a", [](auto &suite) {

        int a = 0;

        suite.before([&a]() {
            // you could set up something here
            a = 1;
        });

        suite.after([&a]() {
            // and destroy it again
            a = 0;
        });

        suite.it("is 1", [&a](auto &spec) {
            spec.expect_equals(a, 1);
        });

        suite.it("is still 1", [&a](auto &spec) {
            spec.expect_equals(a, 1);
        });
    });