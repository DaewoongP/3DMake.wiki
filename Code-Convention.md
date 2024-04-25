class Vec3
{
public:
	Vec3();
	Vec3(const Foo& _rhs);
	Vec3& operator=(const Foo& _rhs);
	~Vec3();
	
	friend Vec3 operator+(const Vec3& lhs, const Vec3& rhs);
		
public:
	void Foo() const;
	
public:
	static Vec3 XUnit;	
	
protected:
	virtual void Boo();
	
protected:
	float x, y, z;
	
private:
	void Bar();
	
private:
	float w;	
}