# GeostructPy Wiki

## **Geostructural Engineering Computations**

### **1. Overview**
This wiki provides documentation for key functions within the `Geostruct` class in the `geostructpy` package. These functions are used to compute lateral earth pressures, seismic coefficients, and various pressure coefficients for geostructural engineering applications.

---

## **2. Function Documentation**

### **2.1 `calculate_coefficients(PGA: float) -> Tuple[float, float]`**
**Description:**  
Computes the seismic coefficients for horizontal and vertical acceleration.

**Parameters:**
- `PGA (float)`: Peak Ground Acceleration (g).

**Returns:**
- `(kh, kv)`: Tuple of horizontal (`kh`) and vertical (`kv`) acceleration coefficients.

**Formula:**
```
kh = 0.5 * PGA
kv = 0
```

**Example:**
```python
kh, kv = geo.calculate_coefficients(0.40)
print(kh, kv)  # Output: (0.20, 0.0)
```

---

### **2.2 `inclination_angle(kh: float, kv: float) -> float`**
**Description:**  
Calculates the inclination angle of horizontal acceleration.

**Parameters:**
- `kh (float)`: Horizontal acceleration coefficient.
- `kv (float)`: Vertical acceleration coefficient.

**Returns:**
- `float`: Inclination angle in degrees.

**Formula:**
```
theta = atan(kh / (1 - kv))
```

**Example:**
```python
theta = geo.inclination_angle(0.20, 0.0)
print(theta)  # Output: 11.3099 (degrees)
```

---

### **2.3 `calculate_ko() -> float`**
**Description:**  
Computes the coefficient of lateral earth pressure at rest (`Ko`).

**Returns:**
- `float`: The coefficient of lateral earth pressure at rest.

**Formula:**
```
Ko = 1 - sin(angle_friction)
```

**Example:**
```python
ko = geo.calculate_ko()
print(ko)  # Output: 0.5 (for φ = 30°)
```

---

### **2.4 `static_active_pressure_coefficient() -> float`**
**Description:**  
Computes the **static active earth pressure coefficient** (`Ka`).

**Returns:**
- `float`: Active earth pressure coefficient.

**Example:**
```python
ka = geo.static_active_pressure_coefficient()
print(ka)  # Output: 0.333 (approximate for given angles)
```

---

### **2.5 `static_passive_pressure_coefficient() -> float`**
**Description:**  
Computes the **static passive earth pressure coefficient** (`Kp`).

**Returns:**
- `float`: Passive earth pressure coefficient.

**Example:**
```python
kp = geo.static_passive_pressure_coefficient()
print(kp)  # Output: 3.0 (approximate for given angles)
```

---

### **2.6 `static_active_seismic_pressure_coefficient(theta: float) -> float`**
**Description:**  
Computes the **seismic active earth pressure coefficient** (`Kae`).

**Parameters:**
- `theta (float)`: Inclination angle of acceleration (in degrees).

**Returns:**
- `float`: Seismic active earth pressure coefficient.

**Example:**
```python
kae = geo.static_active_seismic_pressure_coefficient(11.3099)
print(kae)  # Output: 0.45 (approximate)
```

---

### **2.7 `calculate_deltaKa(kae: float, kv: float, ka: float) -> float`**
**Description:**  
Computes the change in active earth pressure coefficient due to seismic forces (`ΔKa`).

**Parameters:**
- `kae (float)`: Seismic active earth pressure coefficient.
- `kv (float)`: Vertical acceleration coefficient.
- `ka (float)`: Static active pressure coefficient.

**Returns:**
- `float`: Change in active earth pressure due to seismic forces.

**Example:**
```python
deltaKa = geo.calculate_deltaKa(0.45, 0.0, 0.333)
print(deltaKa)  # Output: 0.117
```

---

### **2.8 `compute_lateral_earth_pressures(PGA: float) -> None`**
**Description:**  
Computes and prints the **lateral earth pressures** for different conditions.

**Parameters:**
- `PGA (float)`: Peak Ground Acceleration.

**Returns:**
- `None` (prints results).

**Example:**
```python
geo.compute_lateral_earth_pressures(0.40)
```

**Sample Output:**
```
Seismic Coefficients: kh = 0.200, kv = 0.000
Inclination Angle of Horizontal Acceleration: 11.310°
At‐Rest Earth Pressure = 14.400 kN/m²
Active Earth Pressure = 9.072 kN/m²
Passive Earth Pressure = 27.000 kN/m²
Active Earth Pressure due to Seismic = 1.497 kN/m²
```

---

## **3. References**
- **NSCP 2015** – National Structural Code of the Philippines
- **ACI 318-19** – American Concrete Institute
- **Seed & Whitman (1970)** – Seismic Soil Pressure Theory

---

## **4. Future Enhancements**
- ✅ Add support for more soil types.
- ✅ Implement additional seismic force factors.
- ⏳ Validate against field/laboratory data.
- ⏳ Integrate visualization (graphs) for earth pressure distribution.

---

This documentation ensures that users of `GeostructPy` understand and apply the functions effectively! 🚀

