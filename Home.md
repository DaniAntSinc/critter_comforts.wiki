Not really a wiki page; I'm just transpiling some code without access to an editor

```
using System.Collections;

public class MersenneTwister {
  private const int N = 624;
  private const int M = 397;
  private const int MATRIX_A = 0x9908_B0DF;
  private const int UPPER_MASK = 0x8000_0000;
  private const int LOWER_MASK = 0x7FFF_FFFF;
  private Dictionary<int, int> mask;

  public MersenneTwister(int seed) {
    mask = new Dictionary<int, int>;
    int[] maskKeys = new { 14, 21, 31 };
    foreach (int key in maskKeys) {
      mask.Add(key, ~((~0) << key));
    }
    int maskThirtyOne;
    mask.TryGetValue(31, out maskThirtyOne);
    mask.Add(32, maskThirtyOne | (maskThirtyOne << 1));
    InitWithInteger(seed);
  }
  // ...
  private int initWithInteger(int integerSeed) {
  }
  // ...
  private int int32() {
  }
  /* generates a random number on [0,1)-real-interval */
  private float realHalfOpen() {
  }
    /*
  Takes 2 integers, treats them as unsigned 32-bit integers, and adds them.
  It works by splitting each integer into 2 "half-integers",
  then adding the high and low half-integers separately.
  A slight complication is that the sum of the low half-integers
  may not fit into 16 bits; any "overspill" is added to the sum
  of the high half-integers.
  */
  private int bitAdd(int n1, int n2) {
  }
    /*
  a and b, considered as unsigned integers, can be expressed as follows:
    a = 2**16 * a1 + a2,
    b = 2**16 * b1 + b2,
  where
    0 <= a2 < 2**16,
    0 <= b2 < 2**16.
  given those 2 equations, what this function essentially does is to
  use the following identity:
    a * b = 2**32 * a1 * b1 + 2**16 * a1 * b2 + 2**16 * b1 * a2 + a2 * b2
  note that the first term, i.e. 2**32 * a1 * b1, is unnecessary here,
  so we don't compute it.
  we could make the following code clearer by using intermediate
  variables, but that would probably hurt performance.
  */
  private int bitMultiply(int a, int b) {
  }
}
```