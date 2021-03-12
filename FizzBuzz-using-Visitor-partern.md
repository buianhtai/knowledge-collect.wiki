```java
package vc.fn.psws;

import java.util.ArrayList;
import java.util.List;

public final class FizzBuzzRunner {

    int[][] a = {
        {10, 20, 50, 100, 500},
        {1, 3, 5, 6, 10}
    };


    int range;

    private FizzBuzzRunner(int range) {
        this.range = range;
    }

    private void run() {
        FizzBuzzVisitor visitor = new FizzBuzzPrintVisitor(new ConsolePrinter());
        for (int i = 1; i <= range; ++i) {
            FizzBuzzFactory.create(i).accept(visitor);
        }
    }

    public static void main(String[] args) {
        if (FizzBuzzTest.runTests()) new FizzBuzzRunner(100).run();
    }
}

interface FizzBuzzVisitor {
    void visit(Fizz fiz);

    void visit(Buzz buzz);

    void visit(FizzBuzz fizBuzz);

    void visit(Num num);
}

interface Printer {
    void print(String s);
}

class ConsolePrinter implements Printer {
    public void print(String s) {
        System.out.println(s);
    }
}

class FizzBuzzPrintVisitor implements FizzBuzzVisitor {
    private Printer printer;

    public FizzBuzzPrintVisitor(Printer printer) {
        if (printer == null) throw new NullPointerException();
        this.printer = printer;
    }

    public void visit(Fizz fiz) {
        printer.print("Fizz");
    }

    public void visit(Buzz buzz) {
        printer.print("Buzz");
    }

    public void visit(FizzBuzz fizBuzz) {
        printer.print("FizzBuzz");
    }

    public void visit(Num num) {
        printer.print(Integer.toString(num.getVal()));
    }
}

interface IFizzBuzz {
    void accept(FizzBuzzVisitor visitor);
}

class Fizz implements IFizzBuzz {
    public void accept(FizzBuzzVisitor visitor) {
        visitor.visit(this);
    }
}

class Buzz implements IFizzBuzz {
    public void accept(FizzBuzzVisitor visitor) {
        visitor.visit(this);
    }
}

class FizzBuzz implements IFizzBuzz {
    public void accept(FizzBuzzVisitor visitor) {
        visitor.visit(this);
    }
}

class Num implements IFizzBuzz {
    private int val;

    public Num(int val) {
        this.val = val;
    }

    public int getVal() {
        return val;
    }

    public void accept(FizzBuzzVisitor visitor) {
        visitor.visit(this);
    }
}

final class FizzBuzzFactory {
    private FizzBuzzFactory() {
    }

    public static int bit(int i) {
        return (i == 0) ? i : i / i;
    }

    public static IFizzBuzz create(int i) {
        int switchVal = bit(i % 3) + (bit(i % 5) << 1);
        IFizzBuzz result = null;
        switch (switchVal) {
            case 0:
                result = new FizzBuzz();
                break;
            case 1:
                result = new Buzz();
                break;
            case 2:
                result = new Fizz();
                break;
            case 3:
                result = new Num(i);
                break;
        }
        return result;
    }
}

/* Simple test framework */
final class FizzBuzzTest {
    private static List<Test> tests = new ArrayList<Test>();

    private FizzBuzzTest() {
    }

    public static boolean doTest(Test test) {
        String msg = test.run();
        if (msg != null) {
            System.err.println("Failed test " + test.getName());
            System.err.println("\t" + msg);
            return true;
        }
        return false;
    }

    private static abstract class Test {
        String name;

        public String getName() {
            return name;
        }

        public Test(String name) {
            FizzBuzzTest.tests.add(this);
            this.name = name;
        }

        public abstract String run();
    }

    public static boolean runTests() {
        for (Test test : tests)
            if (doTest(test))
                return false;
        return true;
    }

    /* Define tests here */
    static {
        new Test("testFactory") {
            public String tryNum(int i, Class expected) {
                IFizzBuzz result = FizzBuzzFactory.create(i);
                if (result == null) {
                    return "FizzBuzzFactory returned null! expected " + expected.toString();
                }
                if (!expected.isInstance(result)) {
                    return "FizzBuzzFactory return wrong value, expected " + expected.toString() + " for " + i;
                }
                return null;
            }

            class FacTestPair {
                public final int num;
                public final Class c;

                public FacTestPair(int num, Class c) {
                    this.num = num;
                    this.c = c;
                }
            }

            public String run() {
                List<FacTestPair> testPairs = new ArrayList<FacTestPair>();
                testPairs.add(new FacTestPair(3, Fizz.class));
                testPairs.add(new FacTestPair(5, Buzz.class));
                testPairs.add(new FacTestPair(15, FizzBuzz.class));
                testPairs.add(new FacTestPair(1, Num.class));
                for (int i = 1; i < 10000; ++i) {
                    FacTestPair newPair;
                    if ((i % 3) == 0 && (i % 5) == 0) newPair = new FacTestPair(i, FizzBuzz.class);
                    else if ((i % 3) == 0) newPair = new FacTestPair(i, Fizz.class);
                    else if ((i % 5) == 0) newPair = new FacTestPair(i, Buzz.class);
                    else newPair = new FacTestPair(i, Num.class);
                    testPairs.add(newPair);
                }
                for (FacTestPair ftp : testPairs) {
                    String errStr = tryNum(ftp.num, ftp.c);
                    if (errStr != null) return errStr;
                }
                return null;
            }
        };

        abstract class ValidatingPrinterListener {
            public abstract void validate(String str);
        }

        class Validator extends ValidatingPrinterListener {
            public String expected;
            boolean failed = false;

            public void setExpected(String str) {
                this.expected = str;
            }

            public void validate(String str) {
                failed = !expected.equals(str);
            }

            public boolean getFailed() {
                return failed;
            }
        }
        class ValidatingPrinter implements Printer {
            ValidatingPrinterListener listener;

            ValidatingPrinter(ValidatingPrinterListener listener) {
                this.listener = listener;
            }

            public void print(String str) {
                listener.validate(str);
            }
        }

        new Test("testVisitor") {

            public String run() {
                Validator validator = new Validator();
                FizzBuzzVisitor visitor = new FizzBuzzPrintVisitor(new ValidatingPrinter(validator));

                validator.setExpected("Fizz");
                new Fizz().accept(visitor);
                if (validator.getFailed()) return "Failed on Fizz";

                validator.setExpected("Buzz");
                new Buzz().accept(visitor);
                if (validator.getFailed()) return "Failed on Buzz";

                validator.setExpected("FizzBuzz");
                new FizzBuzz().accept(visitor);
                if (validator.getFailed()) return "Failed on FizzBuzz";

                validator.setExpected("1");
                new Num(1).accept(visitor);
                if (validator.getFailed()) return "Failed on Num";

                return null;
            }
        };

        new Test("alltogethernow") {
            public String run() {
                Validator validator = new Validator();
                FizzBuzzVisitor visitor = new FizzBuzzPrintVisitor(new ValidatingPrinter(validator));

                validator.setExpected("1");
                FizzBuzzFactory.create(1).accept(visitor);
                if (validator.getFailed()) return "Failed on Num";

                validator.setExpected("Fizz");
                FizzBuzzFactory.create(3).accept(visitor);
                if (validator.getFailed()) return "Failed on Fizz";

                validator.setExpected("Buzz");
                FizzBuzzFactory.create(5).accept(visitor);
                if (validator.getFailed()) return "Failed on Buzz";

                validator.setExpected("FizzBuzz");
                FizzBuzzFactory.create(15).accept(visitor);
                if (validator.getFailed()) return "Failed on FizzBuzz";

                return null;
            }
        };
    }
}
```