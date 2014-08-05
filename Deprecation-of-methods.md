### Justification
Processing provides a number of convenience methods, not all of which can be readily implemented in ruby-processing. Some of these methods were/are provided in ruby-processing using a hack to make class methods available as instance methods, this is unsatisfactory, but also unecessary where good/better alternatives exist using ruby. The current ruby-processing-2.5.1 does not remove these methods (but this will happen on the next release "ruby-processing-2.6.0", where the hack that provided them will also go). 
### Methods being deprecated
pow, second, minute, hour, day, month, year, sq,  degrees, radians, mag, println, hex, abs, binary, ceil, nf, nfc, nfp, nfs, round, trim, unbinary, unhex
### Alternatives
1. `pow(a, b)` use `a**b` _ruby methods have always been preferred_
2. `day` use `t = Time.now` and `t.day` _avoid magic methods_
3. `hour` use `t = Time.now` and `t.hour` _avoid magic methods_
4. `minute` use `t = Time.now` and `t.min` _avoid magic methods_
5. `second` use `t = Time.now` and `t.sec` _avoid magic methods_
6. `year` use `t = Time.now` and `t.year` _avoid magic methods_
7. `sq(a)` prefer `a * a` _avoid pointless convenience methods_ 
8. `degrees(theta)` prefer `theta.degrees` _in ruby everything is an object_
9. `radians(theta)` prefer `theta.radians` _in ruby everything is an object_
10. `hex(string)` prefer `string.hex` _a regular ruby method_
11. `println(val)` prefer `puts val` or even `p val`
12. `abs(val)` prefer `val.abs` _in ruby everything is an object_
13. `round(val)` prefer `val.round` _in ruby everything is an object_
14. `ceil(val)` prefer `val.ceil` _in ruby everything is an object_
15. `binary(c)` prefer `c.to_s(2)` _in ruby everything is an object_
16. `unbinary(string)` prefer `string.to_i(base=2)` _in ruby everything is an object_
17. `unhex(string)` prefer `string.to_i(base=16)` _in ruby everything is an object_
18. `trim(string)` prefer `string.strip` _in ruby everything is an object_
19. 'nf(num, digit)` prefer `x.to_s.rjust(3, "0")`
20. 'nf(num, left, right)` prefer `num.to_s.rjust(left, "0").ljust(left + right, "0")` better if you'd never seen the processing version (works for floats and int)

etc....
nf, nfp, nfs, nfp formatting methods are all readily replace in ruby `sprintf` is your friend. But you may also want to use `x.to_s.rjust(3, "0")` or the sinister cousin `x.to_s.ljust(3, "0")` to force padding with leading or trailing zeroes (or spaces whatever) to replace `nf`.
