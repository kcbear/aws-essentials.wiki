1. use spring boot/ actuator to control the readiness of POD readiness

@Functional
interface ReadinessObserver {
 void update(boolean ready);
}

class HealthIndicator extends AbstractHealthIndicator implements ReadinessObserver {

 @Override
  void doHealthCheck(Builder builder) {
      if (ready) {
         builder.up();
      } else {
         builder.outOfService();
      }
  }  
...
}


new AvailabilityController(kafka::open, kafka::close, HealthIndicator)

class AvailabilityController(Runnable startInputs, Runnable stopInputs, ReadinessObserver delegate) {
   void update(boolean ready) {
     
     if (ready) {
       startInputs()
     } else {
       stopInputs()
     }
     delegate.update(ready);
   }
}


class KafkaReceiver(..., ReadinessObserver = AvailabilityController) {










##############

spring/app/application.yml
..

management:
  health:
    probes:
       enabled: true
    appName:
       enabled: true
  endpoint:
   health:
     group:
        readiness:
          includes: readinessState, appName

..

}

############

chart/values.yaml
readinessProbePath: /actuator/health/readiness
livenessProbePath: /actuator/health/liveness
