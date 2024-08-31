```
代码为阿兹卡班毕业生原创，未经明确许可请勿套作抄袭或通过本作盈利，感谢您的配合！！！
```
```Python
import math
def flattenList(nestedList):
    return [item for sublist in nestedList for item in sublist]

class PerlinNoise:
    def __init__(self, seed=0):
        self.gradients = {}
        self.seed = seed
        self.random = self.seededRandom

    def seededRandom(self, x, y):
        seed = self.seed
        n = math.sin(x * 12.9898 + y * 78.233 + seed) * 43758.5453
        return n - math.floor(n)

    def getGradient(self, x, y):
        hash = x * 57 + y * 131
        if hash not in self.gradients:
            self.gradients[hash] = self.random(x, y)
        return self.gradients[hash]

    def interpolate(self, a, b, t):
        return a + (b - a) * (6 * t * t * t * t * t - 15 * t * t * t * t + 10 * t * t * t)

    def noise(self, x, y):
        xFloor = math.floor(x)
        yFloor = math.floor(y)
        x0 = xFloor
        y0 = yFloor
        x1 = x0 + 1
        y1 = y0 + 1

        dx = x - x0
        dy = y - y0

        c00 = self.getGradient(x0, y0)
        c10 = self.getGradient(x1, y0)
        c01 = self.getGradient(x0, y1)
        c11 = self.getGradient(x1, y1)

        n00 = c00 * dx + c00 * dy
        n10 = c10 * (dx - 1) + c10 * dy
        n01 = c01 * dx + c01 * (dy - 1)
        n11 = c11 * (dx - 1) + c11 * (dy - 1)

        nx0 = self.interpolate(n00, n10, dx)
        nx1 = self.interpolate(n01, n11, dx)

        return self.interpolate(nx0, nx1, dy)

def generateMap(width, height, seed, scale):
    perlin = PerlinNoise(seed)
    map = []

    for y in range(height):
        row = []
        for x in range(width):
            noiseValue = 0
            frequency = 1
            amplitude = 1
            maxValue = 0

            # 使用多层噪声叠加
            for i in range(5):
                noiseValue += perlin.noise((x / width * scale) * frequency, (y / height * scale) * frequency) * amplitude
                maxValue += amplitude
                amplitude *= 0.5
                frequency *= 2

            noiseValue /= maxValue

            # 将噪声值缩放到0到63的范围，并取整
            scaledValue = math.floor(noiseValue * 63)+20
            row.append(scaledValue)
        map.append(row)

    return map
```