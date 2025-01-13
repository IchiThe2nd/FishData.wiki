When I begin a project, here's a list of the things I try to consider:

1. What's the data look like? Independent of a form, an API call, a batch job, the data will be in some type of structure. Map the structure.

The Neptune data could be represented by the following:

```go
package response

type NeptuneResponse struct {
    Ts time.Time
    Payload []Status
    ... any other response metrics you want to keep track of
}

type Probe struct {
    Name  string
    Value float64
    Type  string // Optional, as some probes might not have a type
}

type Outlet struct {
    Name     string
    OutputID int
    State    string
    DeviceID string
}

type Status struct {
    Hostname      string
    Serial        string
    Timezone      float64
    Date          time.Time
    PowerFailed   *time.Time // Pointer for optional field
    PowerRestored *time.Time // Pointer for optional field
    Probes        []Probe
    Outlets       []Outlet
}
```
Some of these fields could become enums in further refactoring. This mapping exercise is independent of programming language or problem set. Types can be diagramed in a number of ways and then transcribed to the needed language. 

2. Map the response to a DTO (Data Transfer Object). We don't want our internal storage and processing to be coupled to an outside source, even if the shape of the data does not change.

```go
package mappers

type Mappable[T any] interface {
    ToDTO() T          // Converts the domain object to a DTO
    FromDTO(dto T) error // Populates the domain object from a DTO
}
```
 and now the request package looks something like this:

```go
package request

import "errors"

func (p *Probe) ToDTO() ProbeDTO {
    return ProbeDTO{
        Name:  p.Name,
        Value: p.Value,
        Type:  p.Type,
    }
}

func (p *Probe) FromDTO(dto ProbeDTO) error {
    if dto.Name == "" {
        return errors.New("probe name cannot be empty")
    }
    p.Name = dto.Name
    p.Value = dto.Value
    p.Type = dto.Type
    return nil
}

// etc...
```

3. Create repository interface (persistence).
```go
package repository

import "domain"

type ProbeRepository interface {
    Save(dto domain.ProbeDTO) error
    FindByName(name string) (domain.ProbeDTO, error)
    // Whatever...
}
```

This is where testing can become tricky, we don't own the persistence framework and even if we did, we want to decouple it. When we need to test code we don't control, we can test if we called a function in the interface. We do not want to spy on concrete methods, only interface contracts we do not own. For example:

```go
type SpyProbeRepository struct {
	Calls []domain.ProbeDTO // Captures Save calls for inspection
}

func (s *SpyProbeRepository) Save(dto domain.ProbeDTO) error {
	s.Calls = append(s.Calls, dto)
	return nil // No error for the test
}

func (s *SpyProbeRepository) FindByName(name string) (domain.ProbeDTO, error) {
	return domain.ProbeDTO{}, nil
}
```



